## Chapters and blocks
A [`GtPdfwFlowDocument`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFlowDocument.class.st) is a sequence of chapters made of blocks: paragraphs, headings, code blocks, lists, quotes, tables, figures, indented groups, placeholders, page breaks and anchors. Paragraphs hold inline runs, each with a face, size, colour and background; link runs lead to a web address, a destination or another chapter. A [`GtPdfwFlowBuilder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFlowBuilder.class.st) builds them, as in [`smallBook`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwFlowExamples.class.st#L311).

## Style and template
[`GtPdfwStyle`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwStyle.class.st) holds every measure the layout uses, and a custom style is a subclass of it. [`GtPdfwPageTemplate`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageTemplate.class.st) gives the page size and margins and draws the running header and the footer with the page label. A document's Style and Template views show their values. The layout computes only with integers and fractions, so a document always breaks the same way.

## Lines
A paragraph breaks after spaces, and inside a word only when the word alone is wider than the line. Line ends in the text start new lines. A code line is cut only where it is too wide, and continues indented on the next line. There is no hyphenation and no justification.

## Pages
Blocks are placed from top to bottom, separated by the largest of the spaces asked for around them. A paragraph splits between lines but never leaves a lone line on either side of the break; a heading moves to the next page together with the start of what follows it; a table repeats its header row on each page it continues on; a figure and its caption move to the next page as a whole. A table row, a placeholder or a figure with its caption that is taller than a page is placed anyway and reported as a problem, [`GtPdfwOverfullBox`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwOverfullBox.class.st). When the header row alone is taller than a page, it is reported too, and so is every row that then lands below the bottom of its page.

## Laid-out pages
The layout turns a chapter into laid-out pages, each with a box for every line of every block. The snippet below answers the first page of a chapter whose last paragraph is split across a page break, after a series of one-line paragraphs; its Preview with boxes outlines every box.

```smalltalk
GtPdfwLayoutExamples new paragraphSplitsTwoAndTwo first
```

## Contents, outline and page labels
A document with more than one chapter begins with a table of contents, unless [`tableOfContents:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFlowDocument.class.st#L181) turns it off. Its number of pages is known before the first chapter is laid out, and its entries are written at the end, when the first page of every chapter is known. Chapters and their upper headings become outline items, every heading is a destination, and the contents pages get roman page labels while the chapters get decimal ones.

## Chapter by chapter
A flow document builds and lays out a single chapter at a time, and keeps nothing of a chapter once its last command has been taken. While writing, what the document writer keeps grows only by small entries: page references, destinations, outline items, the codes of the characters used, and the offset, digest and kind of each object written. The Retained state view of the streaming example counts them.


| Kind | Count |
| --- | --- |
| objects (offset, MD5, kind) | 58 |
| page references | 11 |
| font resources | 2 |
| font codes | 56 |
| ExtGState references | 0 |
| image identities | 0 |
| images and forms (kind, reference) | 0 |
| destinations | 20 |
| destination names linked | 5 |
| outline items | 15 |
| page labels | 2 |
| deferred pages waiting | 0 |
| problems | 0 |
| open page: content bytes | 0 |
| open page: resource names | 0 |
| open page: link annotations | 0 |


