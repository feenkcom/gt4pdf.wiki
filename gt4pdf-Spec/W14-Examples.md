### W14.1 Classes and style
All rules of §C4 apply. Package `GtPdfw-Examples`: `GtPdfwValueExamples` (W1), `GtPdfwFileWriterExamples` (W1), `GtPdfwDrawingExamples`
(W2), `GtPdfwExecutionExamples` (W2, W5), `GtPdfwFontExamples` (W3), `GtPdfwTextExamples` (W3), `GtPdfwImageExamples` (W4),
`GtPdfwNavigationExamples` (W4), `GtPdfwPlayerExamples` (W5), `GtPdfwLayoutExamples` (W6), `GtPdfwFlowExamples` (W6),
`GtPdfwLepiterExamples` (W7), `GtPdfwFigureExamples` (W7, W8), `GtPdfwBookExamples` (W9), `GtPdfwConformanceExamples` (PDF/A-2b,
§W5.11), `GtPdfwViewsExamples` (every phase, §C4.3).

### W14.2 The oracle
`GtPdfwOracle` (package `GtPdfw-Examples`) checks written bytes with Part A. `GtPdfwOracle check: aByteArray pageCount: n` runs checks 1
and 2; `GtPdfwOracle check: aFinishedExecution` runs checks 1–4 on the execution's `bytes`, with its `pageCount` and records;
`checkWithMutool:` adds check 5, and `checkWithMutool: anExecution pages: anInterval` runs check 5 on those pages only. Checks 1–4 need no
mutool and are fast; check 5 is used by a few examples per phase (the "mutool examples", §C5.3). It answers a `GtPdfwOracleResult`
(views Checks and Mismatches) whose `isSuccess` holds when:
1. `GtPdfiDocument bytes: aByteArray name: 'GtPdfw' backend: GtPdfiNoBackend new` has no findings (Part A keeps the data of an image
   filter such as `/DCTDecode` encoded, without a finding);
2. its page count is n;
3. on every recorded page, the operator names of its operations (`page operations collect: [:each | each name]`) equal the concatenation
   of the `operators` of its command records; the same for every form drawn on it, against the form record;
4. for every text-showing operation on a recorded page or its forms, the texts of its codes (for each of `shownStrings`, the codes of
   `stateBefore font codespace codesOf:`, each through `font textMap textOf:`) equal, in order, the texts of the glyph-run entries of the
   command record that contains the operation (§W10.4's rule);
5. when mutool is available (`(GtPdfiMutoolBackend rasterScale: 0) isAvailable`): the document read with that backend is not repaired
   (`backendRepaired`), its dump has no stderr lines, it has no findings beyond those of check 1, and every source rendering of every page
   has no unattributed units. Without mutool check 5 answers "not run" and does not fail.
When no page is recorded (`GtPdfwNoRecording`), checks 3 and 4 answer "not run" and do not fail. Each check that runs is reported, with the bytes it checked, to the current value of `GtPdfwCurrentFileRecorder` (§W3.2), which credits the whole file: checks 3 and 4 only when every page is recorded, and check 5 only when it covers every page.
Every example that writes a PDF passes checks 1–4, then answers the object it is about: `GtPdfwOracle assertedCheckOf: aFinishedExecution` runs checks 1–4 and fails the example with the mismatches, `assertedCheckWithMutoolOf:` does the same with check 5, and `check: aByteArray pageCount: n records: aCollection` checks bytes against records that may come from another document (the examples of what checks 3 and 4 reject). **Geometry check** (`GtPdfw-Tools`, from W5 on,
in a few mutool examples): the pages are `GtPdfwPageSize width: 320 height: 320`; the preview is drawn on a canvas of `320 @ 320`
(`pixelsPerPoint: 1`), the PDF is rasterized with `GtPdfiMutoolBackend rasterScale: 1` (320 × 320 pixels); both rasters are cut into cells
of 16 × 16 pixels (the cell layout of `GtPdfiPixelDiff`), each cell reduced to the mean of each channel, and a cell differs when a
channel mean differs by more than 24/255. The example pages are made of fills whose edges lie on multiples of 16 points and of text no
larger than one cell row; no cell may differ. Without mutool, "not run".

**Written files.** The examples check a written file through one helper, `GtPdfwWrittenFile of: anExecution` (or `ofDocumentWriter:`): `assertSize:md5:id:`, `assertSize:md5:id:startxref:` (also the exact trailer of a document without information: `/Size`, `/Root 1 0 R`, `/ID`, `startxref`), `assertWrites:` (`{number. kind}` in writing order), `assertObjects:` (`{number. kind. offset. object MD5}`), `assertObject:md5:`, `bytesOfObject:` and `textOfObject:` (an object from its number to the LF after `endobj`, as a ByteArray or a String), and `GtPdfwWrittenFile md5Of:` (upper-case hex, as in `EXPECTED-FACTS.md`).

### W14.3 Facts
- **W1–W6**: `spec/writer/EXPECTED-FACTS.md` gives them, computed by `spec/writer/check/ref_writer.py` from the rules of this document.
  Compressed bytes depend on the Flate implementation (`ZLibWriteStream` writes `78 5E…`, Python's zlib `78 9C…`), so whole-file bytes and
  `/ID`s are given only for documents without compressed streams; other facts are on decoded data. The file gives: the values of §W4.2;
  the empty-page document (bytes and `/ID`); the same document written twice; a two-page tree; the content stream of a page with each
  content command alone; the **shapes** page (a script of W2 commands only, defined in the file) with its command records; the state
  tracker's facts (two fills of one colour write one `rg`; a fill inside a group with another colour, then a fill after the group with the
  first colour, writes no `rg` for the last fill, because `Q` restored it); the faces' facts for sansRegular, sansItalic, sansBold,
  sansBoldItalic, monoRegular and monoBold (PostScript names, glyph counts, the glyphs of `Hello, World`); codes in first-use order for
  `Hello, World`; the subset of `Hello, World` (its tables, glyph count 10, size, MD5 of the uncompressed bytes, tag); `Ä` (composite,
  glyph 58 in those faces) closing over its components; the ToUnicode CMap of `Hello`; a three-level outline with its `/Count`s; page
  labels i, ii, 1, 2; a 1×1 JPEG and its image dictionary; the line breaks of fixed paragraphs at fixed widths; table-of-contents page
  counts. Each example asserts exactly those values; the facts of the bullets below are asserted from the rules.
- **Errors**: a reserved number left unwritten and a number written twice raise `GtPdfwWriterError`; a content command outside a page and
  an unbalanced group raise `GtPdfwCommandError`.
- **W4**: an RGBA form gives a soft mask, an opaque one none; a JPEG (the 1×1 JPEG whose bytes the facts file gives) passes through with
  the same bytes; the same image drawn on two pages is one object; a form used twice is one object; deferred pages whose content names
  the labels of later pages.
- **W2** (from the rules): links to a defined destination, to a URI with a non-ASCII character (percent-encoded) and to an undefined
  destination (problem).
- **W5**: the preview element of the shapes page draws headless without error and has the page's ratio; stepping the shapes page to k and
  back once gives records equal, by index, description, byte interval, operators and object numbers, to those of `runTo: k − 1`;
  the PDF of the current page (`currentPageExecution`) passes the oracle after every step from the first begin page on; the inspection maps every operation of the
  shapes page to its command; the debugger example of §W10.5; one geometry-check example (§W14.2).
- **W6**: one example per pagination rule of §W8.4 (split with 2/2 lines, heading with next, code split, table split with header
  repeated, figure moved, overfull row, overfull placeholder, page break at the top of a frame); a three-chapter document's table of contents, outline and labels;
  **streaming**: a `GtPdfwGeneratedChapterSource` of 50 chapters of 2 pages each, written with `GtPdfwNoRecording`: `retainedState` grows
  by one page reference per page, one destination per chapter and per heading, one outline item per chapter and per heading of level
  2–3, nothing else (a smaller variant of 5 chapters, `streamingFiveChapters`, is fast enough for documentation), and
  after `Smalltalk garbageCollect` no chapter built before the current one is alive (the source keeps a weak collection of the chapters it
  built).
- **W7** (facts added by W7 to `EXPECTED-FACTS.md`, checked independently): the fixture database of §W14.4 exported with raster figures:
  its chapters, blocks per snippet, links, problems and appendix exactly; a highlighted Pharo snippet in which `self` and a literal have
  colours other than black; a raster figure of a 200×100 element with a red background (`Color red`) is 400×200 pixels, red at the centre,
  and its natural size is 200 × frame width / 600 points wide.
- **W8**: vector figures of a `BlTextElement` (text commands whose glyph ids equal those of `(GtPdfwFonts sansRegular) glyphRunFor:`), of
  nested transformed and clipped elements (groups), of a translucent fill (a graphics state), and of an element with a shadow (raster
  fallback and its problem); the oracle passes on each, including check 4 inside the forms.
- **W9**: `GtPdfwBookExamples` exports, with `GtPdfwNoFigures`, the first 20 pages of the Glamorous Toolkit Book in table-of-contents
  order that have at least one text snippet and no more than 40 snippets (record the titles found), within 30 s, and asserts its pages
  and chapters. The numbers of links and figures change with the version of the book, so it asserts only that every figure is skipped
  and that every link to a page not exported is counted as a problem.
  The whole book is exported by phase W9 (§W15.9), not by an example.

### W14.4 Lepiter fixtures
`GtPdfwLepiterFixtures` (package `GtPdfw-Examples`) builds, in memory (`LeDatabase new`, pages, snippets), a database with: one page per row
of the two mapping tables of §W11.4 that plain GT can build without network or special packages (text with every node kind, a table, code
blocks with each language case, every annotation kind with and without label and expanded, a Pharo snippet, an example snippet in each
combination of `noCode`, `codeExpanded`, `previewExpanded`, an element snippet with and without visible code, a slideshow made of a
`GtPdfwExamplesSlideshow` class in the examples package, a picture whose PNG file is written under `FileLocator temp / 'gtpdfw'`), nested
snippets five and six deep, pages linking to each other, to a page outside the export and to a missing page, and a table of contents.

