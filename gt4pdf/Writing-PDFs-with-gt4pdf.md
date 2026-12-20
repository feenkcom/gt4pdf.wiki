## Two levels
GtPdfw writes PDFs from Smalltalk at two levels. At the drawing level, a [`GtPdfwScript`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwScript.class.st) collects commands on pages, at positions the author gives in PDF coordinates. At the flow level, a [`GtPdfwFlowDocument`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFlowDocument.class.st) holds chapters of headings, paragraphs, lists, tables, code and figures, and a layout breaks them into lines and pages. Both levels end in the same kind of commands, and everything that runs them is shared.

## A drawing-level script
The shapes script fills rectangles, one of them in a rotated group and one translucent, fills a triangle inside a clip, strokes a dashed curve, and links a rectangle to a named place on the same page. Its Preview is drawn by GtPdfw from the commands, without reading a PDF.

![GtPdfwDrawingExamples>>#shapesScript](images/Writing-PDFs-with-gt4pdf-1.png)

## A small flow document
The small book has two chapters. The first one uses most kinds of blocks, and one of its links leads to the second. The Chapters view lists them before anything is laid out.


| Index | Level | Title | Destination |
| --- | --- | --- | --- |
| 1 | 1 | Getting started | "chapter-1" |
| 2 | 1 | Next | "chapter-2" |


## What can be seen
Before writing, the commands and blocks can be explored. While writing, the commands run one at a time; each step shows the page so far, what the command added to the file, and the graphics state after it. After writing, each operator leads back to its command, and each command to the block and the Lepiter snippet it came from; the written file opens in the gt4pdf inspector ([What gt4pdf shows](What-gt4pdf-shows)) with the same links. [How a PDF is written](How-a-PDF-is-written) and [Stepping through a PDF](Stepping-through-a-PDF) show this in detail.

## Entry points
`pdfBytes` answers the bytes of a script or flow document in readable mode, with uncompressed content and a comment line for each content command; `writeTo:` writes a compact file, with compressed content; `pdfBytesIn:` answers the bytes in the mode it is given. `execution` answers a finished [`GtPdfwExecution`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwExecution.class.st) in readable mode in which every page is recorded. Lepiter pages and databases become flow documents through [`GtPdfwLepiterExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st), described in [Exporting Lepiter pages and databases](Exporting-Lepiter-pages-and-databases). The other pages are [Scripts and commands](Scripts-and-commands), [Fonts and text](Fonts-and-text), [Flow documents](Flow-documents), [The Glamorous Toolkit Book as a PDF](The-Glamorous-Toolkit-Book-as-a-PDF) and [Design decisions of the writer](Design-decisions-of-the-writer).

