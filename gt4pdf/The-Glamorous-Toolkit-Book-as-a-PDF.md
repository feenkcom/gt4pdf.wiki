## The whole book
[`gtBook`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L74) answers an export of the Glamorous Toolkit Book database, configured but not run: vector figures, a figure cache in the temporary directory, a figure log, links to the public book on the web for pages outside the export, and memory measurement. Sending it `exportTo:` writes the book. Every example the book shows runs to draw its figure, except the examples the export skips, unless the figure cache already holds that figure; the examples of labelled annotations run every time.

## Without holding the book
The export never holds the whole book in memory. Chapters are built, laid out and written one after the other, figures are dropped together with their chapter, and objects leave memory as soon as they are written. The result reports, among its figures, links and problems, what the writer still retained at the end.

## The examples
[`firstTwentyBookPagesExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwBookExamples.class.st#L36) exports, without figures, the first pages of the book in table-of-contents order that have text and are not too long, and checks the written file with the gt4pdf inspector ([What gt4pdf shows](What-gt4pdf-shows)). The book changes from one GT version to the next, so the example checks that every figure is skipped and that every link to a page outside the export is counted as a problem, not how many there are. [`gtBookExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwBookExamples.class.st#L75) checks the settings of the whole export without running it.

## A real database
In a real database, some snippets have no PDF form, some annotations name code that is not loaded, some characters have no glyph in the GT fonts and some examples need the network. Each becomes a placeholder or a fallback and a problem of the result, and the export goes on.

