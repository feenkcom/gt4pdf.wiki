### 11.1 Example classes and style
§C4.1 applies. For GtPdfi:
- package `GtPdfi-Examples`; examples answer the object they built (a document, a page, an operation, a diff, a finding…);
- build examples on each other: an example that needs the f2 document calls the example that answers it;
- name examples after what they show (e.g. `f2Document`, `f2PageOperations`, `f4XrefDriftFindings`, `f5WidgetAttribution`);
- classes: `GtPdfiDumpReaderExamples`, `GtPdfiScanExamples`, `GtPdfiDocumentExamples`, `GtPdfiContentExamples` (phase 2),
  `GtPdfiAttributionExamples` (phase 3), `GtPdfiDiffExamples` (phase 4), `GtPdfiOperationTypeExamples` (phase 5, §14.7),
  `GtPdfiCorpusExamples`, `GtPdfiViewsExamples`. Additional instructions may add example classes in their own package.

### 11.2 Fixtures on disk
- `GtPdfiFixtures` (package `GtPdfi-Examples`) answers the spec directory: class-side `specDirectory`, answering the class variable
  `SpecDirectory` when it was set with `specDirectory:`, and otherwise the `spec` folder of the gt4pdf repository where
  Metacello clones it next to the image: `FileLocator imageDirectory asFileReference / 'pharo-local' / 'iceberg' / 'feenkcom' /
  'gt4pdf' / 'spec'`. Examples read files from there and never copy them into methods.
- A fixture document: `GtPdfiDocument bytes: (fixtures/<name>/source.pdf) binaryContents name: '<name>' backend: aBackend`, where
  `aBackend` is `GtPdfiDumpBackend source: (GtPdfiDirectoryDumpSource on: fixtures/<name>/dump)`.
- Fixture names: `GtPdfiFixtures class>>fixtureNames` answers f1–f10 (the earlier examples iterate it), `typedFixtureNames` the f11 pair,
  and `laterFixtureNames` f12–f22. These twelve were added after phase 5 for further rules: `f12-ligatures` (§7.5),
  `f13-linearized` (§6 rules 8 and 9, §5.2), `f14-links` (§5.5), `f15-render-modes` (§7.5 text runs), `f16-literal-eols` (§6 rule 3),
  `f17-direct-annotations` (§4.1, §4.3, §5.5), `f18-object-gaps` (§4.4), `f19-deleted-rows` (§6 rule 9), `f20-to-unicode` and
  `f21-simple-encodings` (§7.8), and the pair `f22-apostrophe-a`/`f22-apostrophe-b` (§7.8, §14.5). Their facts are the f12–f22
  sections of `EXPECTED-FACTS.md`.
- **Corpus**: a corpus is a `GtPdfiCorpus` (abstract, package `GtPdfi-Examples`) answering `keys` (its document keys, sorted by code
  point), `bytesOf: aKey` (the PDF bytes of a document), `factsFile` (the `FileReference` of its per-document facts file) and `facts`
  (key → the per-document facts of that file, parsed with `STONJSON`), and `pairFacts` (pair key `A -> B` → all facts of that diff
  pair, the change categories included). `GtPdfiFileCorpus` (package `GtPdfi-Examples`) is the corpus of
  `GtPdfiFixtures specDirectory / 'corpus'`: it reads the PDFs from there, its `factsFile` is `corpus-facts.json`, and its `pairFacts`
  come from `corpus/pair-facts.json`. The phase-4 and phase-5 corpus examples give `pairFacts` to the check (`corpus:phase:pairs:`,
  §11.3); phase 5 takes the pairs whose facts include `page 1 change categories`, and the check leaves that fact out before phase 5
  (`expectedPairFactsFrom:`), as it adds the document facts phase by phase. A key is the PDF's file name in `corpus/` (e.g.
  `c01-graphics.pdf`); `corpus-facts.json` is `{"backend", "note", "documents": {key → facts}}`. `pair-facts.json` is
  `{"backend", "note", "pairs": {"A -> B" → facts}}` with the keys of both documents (e.g. `p1-ragged.pdf -> p1-justified.pdf`); its
  facts are `objectDifferences` (the count, as a string), `object <path>` (`added`, `removed` or `changed <A> -> <B>`, values printed as
  GtPdfi prints them), `page 1 operations` and `page 1 top-level blocks` (`<A> -> <B>`), `page 1 moved blocks` (`&lt;first&gt;-&lt;last&gt; ->
  &lt;first&gt;-&lt;last&gt;` per moved block, 0-based operation indexes, joined by `, `; empty when none), and four count facts (`page 1 changed
  operations`, `page 1 deleted operations`, `page 1 inserted operations`, `page 1 change categories`) given as JSON objects name →
  count, which the check formats with `GtPdfiCorpusCheck class>>countsString:` before comparing. The corpus check and its examples use only these five selectors; additional instructions
  may add another corpus as a subclass in their own package.

### 11.3 What the examples cover
- `GtPdfiDumpReaderExamples`: every fixture dump reads; each of the 13 rejection cases of `check_validator_rejects.py` (applied to the f2
  dump loaded into a `GtPdfiInMemoryDumpSource`) is one example answering the `GtPdfiDumpFormatError` it raised, asserting the path given there.
- `GtPdfiScanExamples`: the byte-scan facts of f1–f10 in `EXPECTED-FACTS.md`, exactly (segments, offsets, revisions, sections, findings),
  plus exactly the three synthetic cases listed under "Synthetic scan cases" in `EXPECTED-FACTS.md` (built from f2's bytes in the
  example). The corpus covers the other scan rules (19-byte rows, `stream` + CR, wrong `/Length`, indirect `/Length`, drift, startxref
  mismatch): 19-byte rows in `c09-cr-line-endings.pdf` (2 sections) and `c10-scan-anomalies.pdf` (one section of 19-byte and one of
  21-byte rows); `stream` + CR in `c07-annotations.pdf` (2), `c09` (4) and `c10` (1); wrong `/Length` in `c09` (4, too long after the
  line-end conversion) and `c10` (too short, too long and missing: 3); indirect `/Length` in `c10` (defined before and after the stream,
  no finding); drift in `c09` (12) and `c10` (1); startxref mismatch in `c09` (3) and `c10` (1). Both are repaired by the backend.
- `GtPdfiDocumentExamples`: backend facts and joined findings of f1–f10 (e.g. f4: repaired + messages + drift; f5: annotation and
  appearance; f6: compressed objects present in both layers with ranges in the decoded object stream; f9: the scan's decode failure
  and the backend's empty stream with its two messages).
- `GtPdfiContentExamples` (phase 2): operation sequences, blocks, codespace (including the mixed-width CMap built in the example),
  the graphics-state facts of f2 and f5 in `EXPECTED-FACTS.md`, the f10 inline-image operations, cross-check.
- `GtPdfiAttributionExamples` (phase 3): owners per fixture as listed in `EXPECTED-FACTS.md`; the f2 glyph area of §7.7; a point query.
- `GtPdfiDiffExamples` (phase 4): f7, f8 (object diff, content diff, and the pixel diff with raster scale 1), f2→f3 object diff. The
  pixel-diff examples build the documents with `GtPdfiMutoolBackend rasterScale: 1`; without mutool they answer the
  `GtPdfiNoPixelDiff` and assert nothing about cells.
- f12–f14 (§11.2): `GtPdfiScanExamples` their byte-scan facts (for f13: one revision, `isLinearized`, the first-page trailer, no
  findings); `GtPdfiDumpReaderExamples` their dumps (empty stderr) and f12's ten glyphs with its two character continuations;
  `GtPdfiDocumentExamples` f13 (also without a backend layer: one page) and f14 (its two annotations, with and without a backend
  layer); `GtPdfiAttributionExamples` f12's owners; `GtPdfiViewsExamples` the views of the three documents and of a character continuation.
- f15–f19 (§11.2): `GtPdfiScanExamples` their byte-scan facts (f19: one `GtPdfiZeroOffsetXrefEntryFinding`, no drift);
  `GtPdfiDumpReaderExamples` their dumps (f17: the direct annotation source, `objectNum` 0, `annotsIndex` 1; f18: four stderr lines);
  `GtPdfiDocumentExamples` f17 (three annotations, two of them direct) and f18 (no findings); `GtPdfiAttributionExamples` the owners
  of f15, f16 and f17's Square appearance; `GtPdfiContentExamples` an operation that spans two streams (no finding), a source that
  interleaves kinds but balances each, `BDC q EMC Q` (no finding), one unbalanced-block finding for a source with two closers that
  find no open block of their kind, one for a marked-content block left open, and one for a `BT` inside an open `BT`.
- `GtPdfiFilterExamples` (§6 rule 5): every filter on bytes built in the example: known strings (`Hello World!` in ASCIIHex
  and ASCII85, the LZW example of PDF 32000-1 §7.4.4.2), round trips through small encoders of the example class, `z` and a final
  partial group, an odd final hexadecimal digit, literal and repeat runs; LZW with `/EarlyChange` 0 and 1 over data that reaches
  12-bit codes and clears a full table; the PNG predictor after LZW, all five PNG row filters at several colour counts and bit depths, the rows of an independent PNG encoder at 3 colours of 4 bits (2 bytes per pixel), and the TIFF predictor at 1, 2, 4, 8 and 16 bits after Flate; partial last rows, an unknown PNG row type (decoded as None, with a problem), rows longer than the data and decode parameter values that are not valid; an LZW table that fills without a clear (the bytes of an independent encoder); ASCII85 with whitespace inside a group and inside `~>`; a single final ASCII85 digit, ignored with a problem, also in a scanned image whose data have no `~>`; an empty filter array; `/DecodeParms` paired with `/Filter` by form; chains
  whose `/DecodeParms` array holds `null`; malformed data of every filter, each answering its `GtPdfiDecodeFailedStream` (Flate with a readable reason for each problem); the four
  image filters keeping their data as `GtPdfiEncodedImageData` (a JPEG made in the example, behind ASCII85); unsupported filters and
  predictors; a one-page PDF built in the example whose contents and images use chains (scan and document without findings; with
  mutool, the backend decodes the same bytes) one with malformed streams (their findings), and one whose `/Filter`, `/DecodeParms` and their items are indirect (decoded as MuPDF decodes them; a finding for a reference that names no object); and `c05-images.pdf` scanned without a
  backend (no findings; every image stream decoded or kept as encoded image data). `GtPdfiViewsExamples` checks the encoded image
  data of the JPEG and of a JPX stream, the JPEG image stream of the built PDF, damaged JPEG data, and backend streams whose Image view decodes when it is shown (also when that decoding fails). `imageViewsOfStreams` checks the Image view of streams that are encrypted, fail before their image filter, or have no image filter.
- `GtPdfiMemoryExamples` (§7.9): the parts of f2 (dump backend) add up to one walk of the document without stops; the estimate of a
  document of at most 8 pages equals its measurement; a page's measurement has no Document part; the Rasters part is empty at raster
  scale 0 and holds the PNG bytes at raster scale 1 (only with mutool); the f8 diff has a Diff part and `A: `/`B: ` parts.
- f20–f22 (§11.2): `GtPdfiScanExamples` their byte-scan facts; `GtPdfiDumpReaderExamples` their dumps (f20: one stderr line).
  `GtPdfiTextExamples` (new, phase-2 style, no backend):
  - the text of every code of f20 and f21 from the fonts alone, with its origin, and the `codeTexts` of their fonts;
  - the tables of `GtPdfiTextEncodings` equal to `text-encodings.json`;
  - the f22 diff without a backend layer: its categories, and the character changes with their texts.
  `GtPdfiTextExamples` also has the agreement of §7.8 over the fixtures (dump backend) and over the corpus
  (`GtPdfiMutoolBackend rasterScale: 0`; without mutool it asserts nothing). `GtPdfiViewsExamples` covers the views of the text maps
  and code texts.
- `GtPdfiCorpusExamples`: one example per phase (`corpusPhase1` … `corpusPhase4`; `corpusPhase5` in §14.7), each answering a
  `GtPdfiCorpusCheck` of `GtPdfiFileCorpus` and asserting that it has no mismatches. `GtPdfiCorpusCheck`, `GtPdfiCorpusEntry` and
  `GtPdfiCorpusMismatch` (package `GtPdfi-Examples`) work on any `GtPdfiCorpus` (§11.2) and on nothing else. The check is created with
  `GtPdfiCorpusCheck corpus: aCorpus phase: aNumber keys: aCollection` (phases 1–3, per document) or `GtPdfiCorpusCheck corpus: aCorpus
  phase: aNumber pairs: aDictionary` (phases 4 and 5, pair key → expected facts). The check holds, per
  document key (or pair key), the expected facts, the actual facts and the mismatches; its views are Documents (key, status, mismatch
  count) and Mismatches (key, fact, expected, actual). Documents are built with `GtPdfiMutoolBackend rasterScale: 0`. If the mutool
  executable does not exist, the check answers itself in a "backend unavailable" state, asserts nothing, and says so in its view.
  Facts per phase: phase 1 — `byteSize` (equal to both the manifest value and the scanned file size), `pdfVersion` (backend layer, the
  manifest value), `pageCount`, `repaired`, `objectCount`, `scanFindings` (count per class of the five scan checks); phase 2 — no
  `GtPdfiOperatorCrossCheckFinding`; phase 3 — `eventCounts`, `glyphCount`, `unattributedUnits` for every source; phase 4 — the pair
  facts of the corpus (`pairFacts`, keys `A -> B`): object diff and content diff of page 1 (e.g. pair key
  `p1-ragged.pdf -> p1-justified.pdf`). Extracting all 22 corpus documents takes about 4 s outside the image. If a corpus example takes longer than 40 s in the
  image, split it into examples `corpusPhase<N>Part1`, `corpusPhase<N>Part2`, …, each covering about 15 consecutive keys in sorted
  order, so that no single MCP call runs longer.
- `GtPdfiViewsExamples` — **selective, not exhaustive** (decided by the user, answering D-014). Every view must still be created as §10
  says, and **every `<gtView>` method must be exercised**, but not on every object of every fixture. `assertObjectPhlowViewsFor:` costs
  a noticeable time per object (most of it in GT's own Meta view, more during a full GC), so choose few objects:
  1. **Document views for every fixture**: the `GtPdfiDocument` of each fixture (f1–f10, both documents of the f7 and f8 pairs; from
     phase 5 on also both documents of the f11 pair) passes `assertObjectPhlowViewsFor:`. These are the main views and must be checked on
     every fixture.
  2. **One representative per class**: for every other GtPdfi class that defines a `<gtView>` method, at least one instance with real
     content passes `assertObjectPhlowViewsFor:` — pick the fixture where the class is most interesting (e.g. a compressed xref entry
     from f6, a widget annotation from f5, an undecoded stream from f9, an inline-image operation from f10). Add a second instance only
     where a view behaves differently (e.g. a page with and without raster, a stream with text and with binary content).
  3. **Null objects**: for each class whose views can meet a null object (no backend, no raster, no range, no appearance), one instance
     in that state, e.g. a document built with `GtPdfiNoBackend`.
  4. **Coverage guard**: one example, `viewClassesCovered`, collects the GtPdfi classes that define `<gtView>` methods (in the packages
     `GtPdfi-Model`, `GtPdfi-Mutool` and `GtPdfi-Examples`) and asserts that each of them is represented by at least one object checked in 2.; it answers the list of classes with
     the object used for each.

  Group the checked objects into examples that each run well under 40 s (about 12 objects per example); each example answers the
  objects it checked. Later phases add representatives for their new classes (phase 2 content sources, operations and blocks; phase 3
  renderings, glyphs, attributions, a point query; phase 4 the diffs). The representatives of `GtPdfiCorpusCheck` and
  `GtPdfiCorpusEntry` come from `GtPdfiFileCorpus`, and the `GtPdfiMissingPageDiff` representative from the corpus pair in which a page
  exists on one side only (no fixture has two pages): the check representative is a phase-1 check of `c01-graphics.pdf`, and the pair
  is `p3-update-once.pdf -> p3-update-twice.pdf` (page 3 exists only in B). The phase-1 split into 51 parts (D-012, D-014) is replaced by
  this rule: restructure those examples accordingly.
- **Crash fallback**: the runner's `document` + `page:<n>` fallback and `failedPages` are exercised with a test double,
  `GtPdfiCrashingMutoolBackend` (package `GtPdfi-Examples`, a `GtPdfiMutoolBackend` whose script throws a JavaScript error for every
  invocation except `document`), because no fixture or corpus PDF crashes the extractor any more (D-011).

