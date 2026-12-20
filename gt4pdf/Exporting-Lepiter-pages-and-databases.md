## Entry points
[`page:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L90) exports one page and [`pages:title:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L99) a list of pages under a title, both with a closing chapter of code references when an annotation names a class or method that exists; [`database:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L47) exports a whole database, without that chapter. [`flowDocument`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L203) answers the flow document before anything is built; [`exportToBytes`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L144) and [`exportTo:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L138) write it in the export's write mode, compact unless [`mode:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L285) gives another, and answer a [`GtPdfwLepiterExportResult`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExportResult.class.st). A file is written under a temporary name and renamed when it is complete; an export stopped by an error deletes what it had written. The export's Settings view shows the figure policy, the figure cache, the public address and the other choices.

## Chapters
Each page becomes a chapter with the page's title; an export of more than one page begins with a table of contents. A database is exported in the order of its table of contents, the depth of each entry giving the chapter's level, followed by the pages the table of contents does not reach, sorted by title. A chapter is built only when the layout asks for it. A chapter opened from a view is built on its own, so looking at it changes nothing in a later export.

## Snippets
A visitor goes through the snippets. Text becomes paragraphs, headings, lists, quotes, tables and code blocks; Pharo code is highlighted with the colours GT gives it; example, element, picture and Wardley map snippets become figures; a snippet without a PDF form becomes a placeholder and a problem. Child snippets are indented below their parent.

## Annotations and links
Class and method annotations become inline code, and can lead to a closing Code references chapter with their sources; an expanded one also adds the class definition or the method source as a code block after its paragraph. A labelled example annotation shows the value of its example when figures are exported and the example succeeds; otherwise it shows its label as written, such as `#printString`. An example annotation that shows its preview expanded adds that preview as a figure after its paragraph. A link to an exported page jumps to its chapter; a link to a page outside the export leads to a public copy of the database when its address is given, and is otherwise drawn in gray and reported.

## Figures
[`GtPdfwElementFigureBuilder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Bloc/GtPdfwElementFigureBuilder.class.st) settles a GT element in a scripter, draws it and answers the figure, or a failed figure that the PDF shows as a placeholder. With vector figures the drawing is recorded as the commands of a form, so text stays text; when the element uses something that cannot be recorded, such as a shadow or an editor, the whole figure becomes a raster image and a problem names the feature. [`rasterFigureOfRedElement`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwFigureExamples.class.st#L229) captures a red element as a raster figure. A figure cache keeps finished figures for the next export.

## Origins
Every block made from a snippet carries an origin that knows the snippet and its page, and the commands made from the block keep it. The Origin view of a command, a command record, a block or a chapter lists the origin, the block, the snippet and the page, and each of them opens with one click. So from a command in a player or a recorded page, the block, the snippet and the page are each a click away. A problem keeps only a summary that names the page and the snippet.

## The fixture database
The examples build a small database in memory, with pages for the kinds of snippets and text nodes, nested snippets, links inside and outside the export, and a table of contents. Exported without figures, each figure is a placeholder. The Chapters view of the result gives each Lepiter page with its level and its first and last page in the PDF.


| Page | Level | First | Last |
| --- | --- | --- | --- |
| GtPdfw fixture | 1 | 2 | 2 |
| Text nodes | 2 | 3 | 3 |
| Tables | 3 | 4 | 4 |
| Code blocks | 2 | 5 | 5 |
| Annotations | 2 | 6 | 6 |
| Snippets | 2 | 7 | 7 |
| Examples | 3 | 8 | 8 |
| Elements | 3 | 9 | 9 |
| Pictures | 2 | 10 | 10 |
| Nesting | 2 | 11 | 11 |
| Links | 2 | 12 | 12 |
| Alpha unlisted | 1 | 13 | 13 |
| Zeta unlisted | 1 | 14 | 14 |


## Problems
The Problems view of the same result lists what could not be exported exactly, each with the page and the snippet it comes from: snippets and annotations without a PDF form, code that does not exist, and links to pages that are missing or outside the export.


| Problem | Description | Origin |
| --- | --- | --- |
| GtPdfwUnsupportedAnnotation | The annotation {{gtTodo is not exported; its source is shown | page "Text nodes", snippet ZwAAAAAAAAAAAAAAAAAAzQ== |
| GtPdfwUnresolvedCodeReference | The code GtPdfwNoSuchClass does not exist | page "Annotations", snippet ZwAAAAAAAAAAAAAAAAAB9Q== |
| GtPdfwUnresolvedCodeReference | The code GtPdfwLepiterFixtures\>\>noSuchMethod does not exist | page "Annotations", snippet ZwAAAAAAAAAAAAAAAAAB9w== |
| GtPdfwUnresolvedCodeReference | The code GtPdfwFigureExamples\>\>noSuchExample does not exist (2 times) | page "Annotations", snippet ZwAAAAAAAAAAAAAAAAAB+Q== |
| GtPdfwUnsupportedAnnotation | The annotation {{gtChanges:fixture.ombu}} is not exported; its source is shown | page "Annotations", snippet ZwAAAAAAAAAAAAAAAAAB/A== |
| GtPdfwUnsupportedAnnotation | The annotation {{gtClass:}} is not exported; its source is shown | page "Annotations", snippet ZwAAAAAAAAAAAAAAAAAB/A== |
| GtPdfwUnsupportedSnippet | A snippet of the class LeUnknownSnippet is not exported; a placeholder stands for it | page "Snippets", snippet ZwAAAAAAAAAAAAAAAAACXg== |
| GtPdfwUnsupportedSnippet | A snippet of the class LeWordSnippet is not exported; a placeholder stands for it | page "Snippets", snippet ZwAAAAAAAAAAAAAAAAACXw== |
| GtPdfwUnresolvedPageLink | The link to "No such page" in "GtPdfw fixtures" names no page; its label is shown in gray | page "Links", snippet ZwAAAAAAAAAAAAAAAAAETQ== |
| GtPdfwPageNotExported | The page "gt4pdf Specification" of "gt4pdf Spec" is linked to but not exported; its label is shown in gray | page "Links", snippet ZwAAAAAAAAAAAAAAAAAETg== |
| GtPdfwUnresolvedPageLink | The link to "Anything" in "zzzzzzzzzzzzzzzzzzzzzzzzz" names no page; its label is shown in gray | page "Links", snippet ZwAAAAAAAAAAAAAAAAAETg== |


