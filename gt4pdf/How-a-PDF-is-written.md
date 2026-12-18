## Commands
A command is an immutable step that carries all it needs: a fill knows its path, colour and fill rule, a text command its glyph run, position and colour. The Commands view of the shapes script lists them in order, each with a one-line description. In a readable file, every command that writes into the page content writes that description as a comment line first; the commands that begin and end a page write none.

![GtPdfwDrawingExamples>>#shapesScript](images/How-a-PDF-is-written-1.png)

## Execution
A [`GtPdfwExecution`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwExecution.class.st) takes commands from a command source ([`GtPdfwCommandSource`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCommandSource.class.st)) one at a time and executes each on a target. The PDF target ([`GtPdfwPdfTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPdfTarget.class.st)) turns a command into operators of the current content stream and into objects of the file; the validating target ([`GtPdfwValidatingTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwValidatingTarget.class.st)) only checks where a command may appear, and the preview target ([`GtPdfwPreviewTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPreviewTarget.class.st)) draws it. The PDF target has a validating target check each command before writing it, and the commands of a form are checked once, when the form is made ([`GtPdfwFormValidatingTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFormValidatingTarget.class.st)), so a form that holds a link or leaves a group open cannot be made. A recording policy ([`GtPdfwRecordingPolicy`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwRecordingPolicy.class.st)) chooses the pages whose records the execution keeps.

## Content bytes
In readable mode, content streams stay uncompressed, and each content command first writes a comment line with its index and description; compact mode compresses them and leaves the comments out. The Content bytes view of the shapes execution shows the page content as it was written.

![GtPdfwDrawingExamples>>#shapesExecution](images/How-a-PDF-is-written-2.png)

## Objects and their order
Objects go to the output as soon as they are complete. When a page ends, its content stream, the images, forms and graphics states it used first, its link annotations and the page object are written; fonts, the page tree, the outline, the names of the destinations and the catalog follow when the document finishes. For each object the file writer keeps only its offset, an MD5 digest and its kind, enough for the cross-reference table and the trailer at the end.

## Same commands, same bytes
Numbers are written by fixed rules from their exact values, dictionaries keep the order in which their keys were added, and nothing depends on the time or on hash order. By default the file identifier is computed from the digests of the objects, so it changes only when the content does.

## Provenance
Each recorded page has a [`GtPdfwPageRecord`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageRecord.class.st) with one [`GtPdfwCommandRecord`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCommandRecord.class.st) per command: the interval of its bytes in the decoded content, its operators, and the objects written while it ran. The records answer which bytes a command wrote, and which command wrote a given byte ([`recordAt:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwContentRecord.class.st#L160)).

## The written file in the inspector
[`inspection`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Tools/GtPdfwExecution.extension.st#L4) reads the written bytes with the gt4pdf inspector ([What gt4pdf shows](What-gt4pdf-shows)) and maps every operation found there back to the command record whose bytes contain it. Its Commands view puts each command next to the operators it wrote and the operations read from the file.

![GtPdfwPlayerExamples>>#shapesInspection](images/How-a-PDF-is-written-3.png)

## Options of a write mode
A write mode is a value with options, each answering a new mode: the deflater that compresses every Flate stream ([`GtPdfwDeflater`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDeflater.class.st)), the version in the header, the rule for the file identifier ([`GtPdfwDocumentIdRule`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDocumentIdRule.class.st): from the content, fixed bytes, or none) and a conformance. [`writeTo:mode:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDocument.class.st#L54) writes a file with them, and a Lepiter export takes one as its [`mode:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L285) setting. The Settings view of a mode lists what it holds.

![GtPdfwFileWriterExamples>>#writeModeOptionsAnswerNewModes](images/How-a-PDF-is-written-4.png)

## PDF/A-2b
With the conformance [`GtPdfwPdfA2b`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPdfA2b.class.st), the document is written for archiving: when it finishes, an XMP metadata stream repeats the information entries and names the standard, and an output intent declares sRGB with a colour profile that [`GtPdfwSrgbProfile`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwSrgbProfile.class.st) builds from the numbers of the sRGB standard. The rest of what GtPdfw writes already follows the rules of PDF/A-2b, such as embedded fonts and printable links. A mode that cannot be PDF/A-2b, without a file identifier or with a newer header, is refused. The Objects written view of the example shows the two objects before the catalog.

![GtPdfwConformanceExamples>>#pdfA2bEmptyPage](images/How-a-PDF-is-written-5.png)

