All rules of §C3 apply. Each class has these views by the end of the phase given; the Preview, Page preview and Drawing views of classes
of W2–W4 are added in W5.

| Object (phase) | Views |
|---|---|
| `GtPdfwValue`, `GtPdfwIndirectObject`, `GtPdfwStream` (W1) | PDF (the serialized bytes as text; binary streams as hex); Tree (arrays and dictionaries) |
| `GtPdfwFileWriter` (W1) | Objects (number, offset, kind, size = next offset − offset) |
| `GtPdfwDocumentWriter` (W1; each view from the phase of its concept) | Summary; Pages; Fonts (W3); Images and forms (W4); Destinations, Outline (W4); Problems; Retained state |
| `GtPdfwScript`, `GtPdfwPageSource` (W2) | Commands (index, command, description, origin; items spawn a `GtPdfwScriptEntry` of the script and the index); Preview (W5) |
| `GtPdfwScriptEntry` (W2) | Description; Preview (W5: the page up to and including the command, highlighted; for a command before the first page or between two pages, a `GtPdfwNoPagePreview` that says so) |
| `GtPdfwCommand` (every class, W2–W4) | Description; Origin (forward to the origin) |
| `GtPdfwPath` (W2) | Segments; Drawing (W5) |
| `GtPdfwExecution` (W2) | Commands (the current page's records: index, command, bytes, operators; then next, and pending from the source); Next command (§W10.5); Content bytes (the current page's decoded content so far, last command's bytes highlighted); Graphics state; Objects written; Problems; Page preview (W5) |
| `GtPdfwPageRecord`, `GtPdfwCommandRecord`, `GtPdfwFormRecord` (W2, W4) | Commands; Bytes (the content with the interval highlighted); Operators; Preview (W5) |
| `GtPdfwTrueTypeFile`, `GtPdfwFontFace` (W3) | Summary (names, units per em, glyphs, metrics, fsType; for faces also the three settings of §W7.2); Tables (tag, offset, length, checksum); Character map (code point, character, glyph, advance); Glyphs (outlines in a grid) |
| `GtPdfwGlyphRun` (W3) | Glyphs (character, code point, glyph, advance); Drawing (W5) |
| `GtPdfwFontResource` (W3) | Codes (code, glyph, text, width, first command index); Subset (tables and sizes, once built) |
| `GtPdfwImage`, `GtPdfwForm` (W4) | Picture (forms: W5; a form without width or height shows a `GtPdfwNoPagePreview` that says so); Summary (size, components, filter, bytes); Commands (forms) |
| `GtPdfwPagePreview`, `GtPdfwPlayer` (W5) | Preview; the player: Commands, Page preview, Content bytes, Graphics state, Objects written (forward to its execution) |
| `GtPdfwInspection` (W5, Tools) | Commands (command, operators, operations); Pages (forward to the document) |
| `GtPdfwFlowDocument`, `GtPdfwChapterSource` (W6) | Chapters (index, level, title, destination); Style; Template (the flow document: forward to its template's Values) |
| `GtPdfwChapter`, blocks (W6) | Blocks (tree); Laid out (the chapter's laid-out pages, each a preview with block boxes); Origin |
| `GtPdfwLaidOutPage` (W6) | Preview with boxes (block, line); Boxes (block, line, rectangle) |
| `GtPdfwStyle`, `GtPdfwPageTemplate` (W6) | Values (every number of §W8.1 / §W8.5) |
| `GtPdfwLepiterExport` (W7) | Chapters (page, level, title — before anything is built); Settings |
| `GtPdfwLepiterExportResult` (W7) | Summary; Chapters (page, level, first and last PDF page); Figures; Links; Problems |
| `GtPdfwOriginSummary` (W2) | Description |
| `GtPdfwLepiterSnippetOrigin`, `GtPdfwLepiterOriginSummary` (W7) | Snippet (forward to the snippet's own view; the summary looks the snippet up by uid in the registered databases); Page |
| `GtPdfwFigureCache` (W7) | Entries (key, kind, size, problems) |
| `GtPdfwProblem` (W2) | Description; Subject; Origin |
| `GtPdfwRetainedState` (W1) | Counts (kind, count) |
| `GtPdfwWriteMode` | Settings (mode, deflater, header version, `/ID` rule, conformance) |
| `GtPdfwSrgbProfile` | Summary (size, tags and their sizes) |

