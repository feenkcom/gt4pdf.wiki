## Commands
A command is an immutable step that carries all it needs: a fill knows its path, colour and fill rule, a text command its glyph run, position and colour. The Commands view of the shapes script lists them in order, each with a one-line description. In a readable file, every command that writes into the page content writes that description as a comment line first; the commands that begin and end a page write none.


| Index | Command | Description | Origin |
| --- | --- | --- | --- |
| 1 | GtPdfwBeginPageCommand | begin page 595.2756 841.8898 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 2 | GtPdfwFillCommand | fill rect 72 700 100 50 rgb 0 0 1 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 3 | GtPdfwFillCommand | fill rect 200 700 100 50 rgb 0 0 1 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 4 | GtPdfwBeginGroupCommand | group matrix 0.866 0.5 -0.5 0.866 300 300 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 5 | GtPdfwFillCommand | fill rect 0 0 50 50 rgb 1 0 0 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 6 | GtPdfwEndGroupCommand | end group | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 7 | GtPdfwFillCommand | fill rect 72 600 100 50 rgb 0 0 1 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 8 | GtPdfwBeginGroupCommand | group matrix 1 0 0 1 0 0 clip rect 72 400 100 100 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 9 | GtPdfwFillCommand | fill path 4 segments rgb 0 0 1 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 10 | GtPdfwEndGroupCommand | end group | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 11 | GtPdfwStrokeCommand | stroke path 3 segments rgb 0 0 0 width 2 dash \[6 3\] 0 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 12 | GtPdfwFillCommand | fill rect 300 600 100 100 rgb 1 0 0 alpha 0.498 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 13 | GtPdfwFillCommand | fill rect 300 450 100 100 rgb 0 0 1 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 14 | GtPdfwLinkCommand | link 72 700 100 50 to destination "start" | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 15 | GtPdfwDestinationCommand | destination "start" top 800 | no origin: made directly in Smalltalk, not from a Lepiter snippet |
| 16 | GtPdfwEndPageCommand | end page | no origin: made directly in Smalltalk, not from a Lepiter snippet |


## Execution
A [`GtPdfwExecution`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwExecution.class.st) takes commands from a command source ([`GtPdfwCommandSource`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCommandSource.class.st)) one at a time and executes each on a target. The PDF target ([`GtPdfwPdfTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPdfTarget.class.st)) turns a command into operators of the current content stream and into objects of the file; the validating target ([`GtPdfwValidatingTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwValidatingTarget.class.st)) only checks where a command may appear, and the preview target ([`GtPdfwPreviewTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPreviewTarget.class.st)) draws it. The PDF target has a validating target check each command before writing it, and the commands of a form are checked once, when the form is made ([`GtPdfwFormValidatingTarget`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFormValidatingTarget.class.st)), so a form that holds a link or leaves a group open cannot be made. A recording policy ([`GtPdfwRecordingPolicy`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwRecordingPolicy.class.st)) chooses the pages whose records the execution keeps.

## Content bytes
In readable mode, content streams stay uncompressed, and each content command first writes a comment line with its index and description; compact mode compresses them and leaves the comments out. The Content bytes view of the shapes execution shows the page content as it was written.


```
% 2 fill rect 72 700 100 50 rgb 0 0 1
0 0 1 rg
72 700 100 50 re
f
% 3 fill rect 200 700 100 50 rgb 0 0 1
200 700 100 50 re
f
% 4 group matrix 0.866 0.5 -0.5 0.866 300 300
q
0.866 0.5 -0.5 0.866 300 300 cm
% 5 fill rect 0 0 50 50 rgb 1 0 0
1 0 0 rg
0 0 50 50 re
f
% 6 end group
Q
% 7 fill rect 72 600 100 50 rgb 0 0 1
72 600 100 50 re
f
% 8 group matrix 1 0 0 1 0 0 clip rect 72 400 100 100
q
72 400 100 100 re
W
n
% 9 fill path 4 segments rgb 0 0 1
50 380 m
250 380 l
150 580 l
h
f
% 10 end group
Q
% 11 stroke path 3 segments rgb 0 0 0 width 2 dash [6 3] 0
2 w
[6 3] 0 d
72 350 m
300 350 l
320 350 400 300 400 250 c
S
% 12 fill rect 300 600 100 100 rgb 1 0 0 alpha 0.498
/GS1 gs
1 0 0 rg
300 600 100 100 re
f
% 13 fill rect 300 450 100 100 rgb 0 0 1
/GS2 gs
0 0 1 rg
300 450 100 100 re
f
% 14 link 72 700 100 50 to destination "start"
% 15 destination "start" top 800

```


## Objects and their order
Objects go to the output as soon as they are complete. When a page ends, its content stream, the images, forms and graphics states it used first, its link annotations and the page object are written; fonts, the page tree, the outline, the names of the destinations and the catalog follow when the document finishes. For each object the file writer keeps only its offset, an MD5 digest and its kind, enough for the cross-reference table and the trailer at the end.

## Same commands, same bytes
Numbers are written by fixed rules from their exact values, dictionaries keep the order in which their keys were added, and nothing depends on the time or on hash order. By default the file identifier is computed from the digests of the objects, so it changes only when the content does.

## Provenance
Each recorded page has a [`GtPdfwPageRecord`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageRecord.class.st) with one [`GtPdfwCommandRecord`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCommandRecord.class.st) per command: the interval of its bytes in the decoded content, its operators, and the objects written while it ran. The records answer which bytes a command wrote, and which command wrote a given byte ([`recordAt:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwContentRecord.class.st#L160)).

## The written file in the inspector
[`inspection`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Tools/GtPdfwExecution.extension.st#L4) reads the written bytes with the gt4pdf inspector ([What gt4pdf shows](What-gt4pdf-shows)) and maps every operation found there back to the command record whose bytes contain it. Its Commands view puts each command next to the operators it wrote and the operations read from the file.


| Index | Command | Operators written | Operations found |
| --- | --- | --- | --- |
| 1 | begin page 595.2756 841.8898 |  |  |
| 2 | fill rect 72 700 100 50 rgb 0 0 1 | rg re f | rg re f |
| 3 | fill rect 200 700 100 50 rgb 0 0 1 | re f | re f |
| 4 | group matrix 0.866 0.5 -0.5 0.866 300 300 | q cm | q cm |
| 5 | fill rect 0 0 50 50 rgb 1 0 0 | rg re f | rg re f |
| 6 | end group | Q | Q |
| 7 | fill rect 72 600 100 50 rgb 0 0 1 | re f | re f |
| 8 | group matrix 1 0 0 1 0 0 clip rect 72 400 100 100 | q re W n | q re W n |
| 9 | fill path 4 segments rgb 0 0 1 | m l l h f | m l l h f |
| 10 | end group | Q | Q |
| 11 | stroke path 3 segments rgb 0 0 0 width 2 dash \[6 3\] 0 | w d m l c S | w d m l c S |
| 12 | fill rect 300 600 100 100 rgb 1 0 0 alpha 0.498 | gs rg re f | gs rg re f |
| 13 | fill rect 300 450 100 100 rgb 0 0 1 | gs rg re f | gs rg re f |
| 14 | link 72 700 100 50 to destination "start" |  |  |
| 15 | destination "start" top 800 |  |  |
| 16 | end page |  |  |


## Options of a write mode
A write mode is a value with options, each answering a new mode: the deflater that compresses every Flate stream ([`GtPdfwDeflater`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDeflater.class.st)), the version in the header, the rule for the file identifier ([`GtPdfwDocumentIdRule`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDocumentIdRule.class.st): from the content, fixed bytes, or none) and a conformance. [`writeTo:mode:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwDocument.class.st#L54) writes a file with them, and a Lepiter export takes one as its [`mode:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Lepiter/GtPdfwLepiterExport.class.st#L285) setting. The Settings view of a mode lists what it holds.


| Setting | Value |
| --- | --- |
| mode | compact |
| deflater | aGtPdfwExamplesCountingDeflater |
| header version | 1.6 |
| document /ID | none |
| conformance | none |


## PDF/A-2b
With the conformance [`GtPdfwPdfA2b`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPdfA2b.class.st), the document is written for archiving: when it finishes, an XMP metadata stream repeats the information entries and names the standard, and an output intent declares sRGB with a colour profile that [`GtPdfwSrgbProfile`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwSrgbProfile.class.st) builds from the numbers of the sRGB standard. The rest of what GtPdfw writes already follows the rules of PDF/A-2b, such as embedded fonts and printable links. A mode that cannot be PDF/A-2b, without a file identifier or with a newer header, is refused. The Objects written view of the example shows the two objects before the catalog.


| Number | Offset | Kind | Size | MD5 |
| --- | --- | --- | --- | --- |
| 4 | 15 | Content | 49 | D6D101BFEDDC299F152EDA8CAAF4C9AD |
| 3 | 64 | Page | 114 | EE051CC658A7196FB395088CD81FBD3C |
| 2 | 178 | Pages | 57 | 19B7D269AC9DC0FB7179433B88F67163 |
| 5 | 235 | Metadata | 576 | B07FD9DC32079F6725302088F36EF678 |
| 6 | 811 | OutputProfile | 2391 | 9EB1DCEB12699954520D3224CDA85B18 |
| 1 | 3202 | Catalog | 257 | 6BC8C0D8D72C6B865A28A4E294EDA83D |


