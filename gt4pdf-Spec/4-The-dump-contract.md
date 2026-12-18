### 4.1 Format
A dump is a set of files (a directory, or in memory):
`manifest.json`, `objects.json`, `pages/NNNN.json` (4 digits, 1-based), `pages/NNNN.png` (optional), `streams/<num>.raw`,
`streams/<num>.decoded`, and `run.json` (written by the runner; optional).
The JSON files must validate against `gtpdfi-dump.schema.json` (`manifest` = root, `objects.json` = `#/$defs/objectsFile`,
pages = `#/$defs/pageFile`, `run.json` = `#/$defs/runFile`). `validate_dump.py` shows the extra cross-file checks.

Semantics the schema cannot express:
- **Device space**: all geometry is in MuPDF device space at scale 1 (unit = 1 point, origin top-left of the page bounds,
  y downwards). `userToDevice` converts PDF user space to device space. Raster pixel = device coordinate × `raster.scale`.
- `bbox` of a path event = bounds of its transformed points (control points included), not widened by the line width.
- Glyphs: `trm` is the glyph matrix (glyph space → device space; glyph space unit = 1 em); `origin` = (`trm[4]`, `trm[5]`);
  `size` = √(trm[2]² + trm[3]²); `advance` = the glyph's horizontal advance in em (e.g. Helvetica `H` = 0.722).
- Values: references carry only the object number (MuPDF does not expose generations). Strings are bytes as lowercase hex.
  Dictionary entries keep the backend's order; never rely on that order.
- `objects.json` lists every object number from 1 to `count − 1`; a free or missing object is `{"kind": "missing"}`.
  `manifest.objects.count` includes object 0.
- `sources` of a page: first `pageContents`, then every annotation (`getAnnotations` order), then every widget (`getWidgets` order).
  Events are in emission order, one list per source. `annotsIndex` is the 0-based position of the source's annotation or widget
  in the page's `/Annots` array (`null` for `pageContents`); it identifies the annotation. `objectNum` is the annotation's object
  number, or 0 when the `/Annots` entry is a dictionary written directly in the array (f17).
- `operatorNames` (only for `pageContents`; annotations and widgets have `[]`) is the sequence MuPDF's processor reports for the
  page content streams. It never contains `gs`, `BI` (inline images), `"` (the extractor cannot install `op_dquote`, §4.3) or `Do` of
  form XObjects, never contains unknown operators, and uses `SCN`/`scn` for both `SC`/`SCN` and `sc`/`scn` (MuPDF cannot distinguish
  them). MuPDF reports a `d` for a `gs` whose ExtGState has `/D` (it applies the dash through its `d` callback). It is only used for
  the cross-check (§7.6).
- `appearanceObjectNum`: the appearance stream the backend used: `/AP /N` if it is a stream; if `/AP /N` is a dictionary,
  the stream selected by `/AS`; otherwise `null` (MuPDF then synthesizes an appearance, or renders nothing).
- `manifest.source.fileName` is informational (the runner names the file `input.pdf`); the document name comes from the caller.
- `run.json`: `stderr` keeps every line the backend printed; `failedPages` lists pages whose extraction crashed. A page listed in
  `failedPages` has no `pages/NNNN.json`; that is the only case where a page file named in the manifest may be missing.
  The reference runner records `executable` by its file name only and runs mutool in `spec/`, so that the arguments name the
  files inside `spec/` relative to it (with `/`): the committed dumps carry no paths of the machine that made them.

### 4.2 The strict reader (`GtPdfiDumpReader`)
- Reads a `GtPdfiDumpSource`: `GtPdfiDirectoryDumpSource` on a `FileReference`, or `GtPdfiInMemoryDumpSource` on a dictionary
  file name → bytes (used by the rejection examples, which load the f2 dump into memory and mutate it).
- Read file bytes, decode them as UTF-8 (`utf8Decoded`), parse with `STONJSON fromString:`; write `run.json` with `STONJSON toString:`.
  Known `STONJSON` limits you do not need to work around: a duplicate key keeps its last value, trailing text after the JSON is ignored,
  and STON syntax beyond JSON is also accepted.
- The reader is **hand-coded**, one check method per schema definition; it does not read `gtpdfi-dump.schema.json` at run time (the
  model must not depend on `spec/`). It enforces **every** constraint of the schema (types, required and unexpected keys, `const`,
  `enum`, `pattern`, `minimum`/`maximum`/`exclusiveMinimum`, `minLength`, `minItems`/`maxItems`) and the cross-file checks of
  `validate_dump.py`: object entries numbered exactly 1, 2, 3, … without gaps; `objects.count` = entries + 1; every
  `rawFile`/`decodedFile` exists and `rawLength` = raw file size; manifest pages numbered `1..pageCount` in order and exactly
  `pageCount` entries; every page file exists unless the page is in `run.json` `failedPages`; a page file's `number` equals the
  manifest's; a raster file exists.
- Errors are `GtPdfiDumpFormatError`s answering `path` and `messageText`. **Path rule**: the file name, then `.key` for an object
  member and `[i]` for an array item (e.g. `pages/0001.json.sources[0].events[3]`). A missing or unexpected key is reported at
  `<container>.<key>`. A tagged union (value, object entry, event — the schema `oneOf`s whose alternatives all have a constant
  `kind`) is dispatched on its `kind`: a missing or unknown `kind` is reported at `<union>.kind`; otherwise errors inside are reported
  at their own path. Other `oneOf`s (nullable values) report at the value's path. A missing or unparseable JSON file is reported at the
  bare file name (e.g. `objects.json`). Within one JSON object, check missing required keys
  (in schema order), then unexpected keys (in sorted order **by code point**, compared explicitly code point by code point), then
  the members (in schema order). The reader stops at the first error,
  checking in this order (as `validate_dump.py` does): `manifest.json`; `run.json` if present (its `failedPages` is needed below);
  `objects.json`; the stream files of each object entry in order; object numbering; `objects.count`; the manifest page list; then for
  each page in order its file's existence, its content, its `number` and its raster file. `check_validator_rejects.py` lists 13 cases
  (applied to the f2 dump) with the exact expected path of each.
- A rejected dump never produces a backend layer. With `GtPdfiDumpBackend` the error is signalled. With `GtPdfiMutoolBackend`
  the document is built from the scan only and gets a `GtPdfiBackendFailedFinding` carrying the error message.

### 4.3 The mutool extractor (you write it)
`GtPdfiMutoolBackend` stores the extractor JavaScript in methods and writes it, with LF line endings (`withUnixLineEndings`), to a
temporary file before each run. It must produce exactly the schema. Keep the script in several short class-side methods (e.g. one per
JavaScript function, each answering a string literal of a few hundred characters) and answer their concatenation from one method, so
that every part can be read and fixed on its own. `reference/dump-poc.js` is a working
version for mutool 1.25.0 and 1.28.6 (item 15 below); you may start from it, but you own the result. Invocation contract:
`mutool run <script> <pdf> <outDir> <rasterScale> <what> <backendVersion>` where `what` is `all`, `document` (manifest and objects
only) or `page:<n>`.

Verified mutool 1.25.0 behaviours you must respect (each one cost time in the prototype):
1. Installing an `op_Do_form` or an `op_BI` processor callback **crashes** mutool (`op_Do_form` on a page whose contents invoke a form
   XObject, `op_BI` on fixture f10). Never install either. Installing `op_dquote` makes `PDFPage.process` throw "TypeError: number is
   not callable" on every page with a `"` (corpus `c13-double-quote.pdf`); do not install it either, so `operatorNames` never contains
   `"` (MuPDF then reports nothing for it, not even its word and character spacing).
2. MuPDF does not call `op_gs_*` reliably; do not report `gs`. For an ExtGState with `/D` it calls `op_d` (reported as `d` at the
   position of the `gs`); `/LW`, `/LC`, `/LJ`, `/ML`, `/RI`, `/FL` and `/Font` report nothing (corpus `c01`, `c14-extgstate.pdf`).
3. `op_Tj` and friends receive a reused, untruncated buffer as the string; never use processor string arguments.
4. `PDFObject.get(key)` and `resolve()` answer a JavaScript `null` (not a PDF null) when absent — guard before calling methods.
5. `isStream()` is true on the indirect reference and false on its `resolve()`d value; read streams from the indirect object.
6. `annotation.process()` only reports the wrapper `q cm Q`; do not use it (annotation `operatorNames` is `[]`).
7. Widgets are not included in `runPageAnnots`; use `page.getWidgets()` and `widget.run(device, matrix)`.
8. `strokeText(text, stroke, ctm, …)` and `clipStrokeText(text, stroke, ctm)` take the stroke state second.
9. `Path.rect(x0, y0, x1, y1)` takes corners, not width and height.
10. mujs (MuPDF's JavaScript) has no `Proxy`, no `String.prototype.substr`; `fn.apply` with a few hundred arguments overflows its stack;
    building strings with `s += c` exhausts memory. Write output through `Buffer` (`write`, `save`), not one big JS string.
11. mujs cannot create directories: the runner creates `<outDir>`, `<outDir>/streams` and `<outDir>/pages` first.
12. There is no version API in JS: the runner runs the mutool executable **with no arguments at all** and takes the version from the
    line `mutool version X.Y.Z` (look in stdout and stderr), then passes it as the last argument.
13. `readFile(path).length` is the file size; `doc.getVersion()` answers `{major, minor}`; colour spaces print as their name;
    `font.advanceGlyph(gid, 0)` answers the advance in em. Never ask it for a glyph with gid −1 (§7.5): write advance 0 for such a
    glyph. Asking prints `FT_Get_Advance(…,-1): invalid glyph index` on stderr and answers a meaningless value. `strokePath` receives
    `undefined` as the colour space of the Lab colour of corpus `c01`: guard before calling `getName` on a colour space
    (`colorSpaceName` then writes `String(cs)`).
14. Neither `getAnnotations()` nor `getWidgets()` answers the position in `/Annots`. Find it (`annotsIndex`, §4.1) in the page's
    `/Annots` array: an indirect entry matches when its `asIndirect()` equals the annotation object's, a direct entry when
    `entry.compare(object)` is false (`compare` answers 0 for equal objects; it is not an equality test). A direct annotation has no
    object number (`isIndirect()` is false): write `objectNum` 0. f17.
15. **Later versions** (checked with 1.28.6, the mutool of Glamorous Toolkit on macOS). Three calls answer differently from 1.26 on;
    the extractor reads each through whichever form exists:
    - the stroke state of `strokePath`, `clipStrokePath`, `strokeText` and `clipStrokeText` is a `StrokeState`: its width is
      `getLineWidth()`, and `stroke.lineWidth` is undefined (the key would be missing, and the dump rejected);
    - `doc.getVersion()` answers one number (`14` for PDF 1.4) instead of `{major, minor}`;
    - a colour space prints as `[ColorSpace DeviceRGB]`; its name is `getName()`, which 1.25 does not have.
    Two behaviours change as well, which the facts (made with 1.25.0) do not cover: from 1.26 an unescaped CR LF in a literal string
    is one LF, as PDF 32000-1 reads it, so the glyphs of such a string no longer match §6 rule 3 (f16); from 1.28 the glyphs of
    clip-mode text (`7 Tr`) come in one `clipText` at `ET`, in another order (f15). The corpus facts and the text agreement over the
    corpus hold on 1.28.6.

### 4.4 The runner (`GtPdfiMutoolRunner`)
- Executable: `GtPdfiMutoolLocation executable` answers a `FileReference`, or outside Windows a command on the `PATH` (lookup below). `GtPdfiMutoolBackend>>isAvailable` is
  `executable exists`. Never test the existence through a string: `asString` of a `FileReference` is `'File @ …'` and of a
  `FileLocator` `'{imageDirectory}\…'`, so such a test is always false and every mutool example would pass vacuously through its
  availability guard. If the executable does not exist, there is no backend layer: the document is built from the scan only with a
  `GtPdfiBackendFailedFinding`.
- **Mutool locations** (package `GtPdfi-Mutool`). `GtPdfiMutoolLocation` is abstract; each concrete subclass is one place where mutool
  may be installed and answers `executable` (a `FileReference`) and `priority` (lower is tried first). The class side
  `GtPdfiMutoolLocation executable` instantiates every subclass, sorts them by `priority`, and answers the executable of the first whose
  `executable exists`; when none exists, the executable of the first one, so that the "not available" finding names where mutool was
  expected. Keep the hierarchy one level deep (only concrete leaves under the abstract root), so that `subclasses` is exactly the list of
  locations; no `perform:`, no class-name checks. The main package has two locations:
  - `GtPdfiImageDirectoryMutoolLocation`, priority 1: `FileLocator imageDirectory asFileReference / 'libraries-extra' /
    'mutool-1.24.2' / 'mutool.exe'`, where a GT install on Windows has it;
  - `GtPdfiPathMutoolLocation`, priority 2: outside Windows, mutool is assumed to be on the `PATH` (the user adds it there), so this
    location is present when `OSPlatform current isWindows` is false, and only then (it overrides the testing method of the root).
    Its executable is a `GtPdfiExecutableOnPath` named `mutool`: a small private class that answers the part of the `FileReference`
    protocol that GtPdfi uses on an executable: `exists` (always true), `fullName` (the name, which the process API looks up on the
    `PATH`) and `printOn:` (the name).

  Additional instructions may add a location in their own package. `GtPdfiMutoolBackend executable:rasterScale:` bypasses the lookup.
- Run commands with GT's process API: `GtExternalProcessBuilder new command: executable fullName; args: anArrayOfStrings; pipeStdout;
  pipeStderr; output` answers a `GtNativeExternalProcessOutput` with `stdout` and `stderr` (strings, empty when nothing was printed)
  and `status`. The exit status is `status code` when `status hasCode`; a process that did not start (e.g. a missing executable) has
  `status hasCode` false — record exit status −1 for it. There is no timeout; accept that.
- The version probe (executable with no arguments, §4.3.12) runs once when the backend is created; it is not recorded in `run.json`.
- Work in a fresh directory `FileLocator temp / 'gtpdfi' / UUID new asString`. Write the PDF bytes as `input.pdf` and the script there.
- `stderr` lines: split the `stderr` string at CRLF, LF or CR and drop empty lines. If no `mutool version` line is found, the version is `unknown`.
  Reading an object number that is in no xref section makes MuPDF print `format error: cannot find object in xref (N 0 R)` and
  `warning: cannot load object (N 0 R) into cache`. The extractor reads every number from 1 to `count − 1`, so these lines come from
  the extractor, not from the file: `run.json` keeps them, but such a line that names a number the dump lists as `missing` raises no
  finding (f18).
- Run `all`. If the exit status is not 0: run `document`; if that succeeds, run `page:<n>` for every page, record every page whose run
  fails in `failedPages` and delete its partial files. Write `run.json` with every invocation (arguments, exit status, stderr lines).
- If `document` fails too, or the strict reader rejects the result, there is no backend layer: the document is built from the scan only,
  with a `GtPdfiBackendFailedFinding`.
- Read the directory with the strict reader into memory, then delete the directory.

