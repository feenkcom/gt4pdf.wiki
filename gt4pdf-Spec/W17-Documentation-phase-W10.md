In the documentation database `gt4pdf` (folder `lepiter-gt4pdf/`), following §C5 entirely. W10 adds a section "Writing PDFs" to the
start page, which links these pages, changes the start page's sentence about the specification to say that it is in `spec/`
(`COMMON.md`, `INSTRUCTIONS.md`, `WRITER.md`), and its first sentence to say that gt4pdf also writes PDFs (GtPdfw); it changes nothing
else of the existing pages. Sizes are upper bounds in text snippets;
live content uses only fast examples that run no mutool (§C5.3):

| Page | At most | Live content |
|---|---|---|
| Writing PDFs with gt4pdf | 6 | the shapes script's Preview; a small flow document's Chapters |
| How a PDF is written | 9 | a script's Commands; its execution's Content bytes; the inspection's Commands; a write mode's Settings; the PDF/A-2b example's Objects written |
| Scripts and commands | 8 | a command record's Bytes; the state-tracker example's execution |
| Fonts and text | 8 | a face's Glyphs; a font resource's Codes; the glyph run of a face with a limited coverage |
| Flow documents | 8 | a laid-out page's Preview with boxes; `streamingFiveChapters`'s Retained state |
| Stepping through a PDF | 6 | the player on the shapes page (collapsed); the debugger in prose |
| Exporting Lepiter pages and databases | 10 | the fixture export with `GtPdfwNoFigures`: its result's Chapters and Problems; a raster figure example named by annotation, not previewed |
| The Glamorous Toolkit Book as a PDF | 6 | the book example and the full export's settings (`{{gtMethod:GtPdfwLepiterExport class>>gtBook}}`) by annotation, never run from the page |
| Design decisions of the writer | 11 | none (prose, no entry numbers) |

Numbers appear only as §C5 allows; no measurement of W9 appears as text. Log in `DECISIONS.md` every page added, merged or left out
compared with this table.

