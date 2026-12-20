## The page builder
[`page:do:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwScript.class.st#L84) hands a [`GtPdfwPageBuilder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageBuilder.class.st) to its block. The builder holds the current fill and stroke colours, stroke style and font, and each drawing message creates a command with that state. A nested builder for a group starts from its parent's state, and what it changes stays inside the group. [`shapesScript`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwDrawingExamples.class.st#L753) uses many of its messages.

## Coordinates and geometry
Positions are in points, with the origin at the bottom left of the page and y pointing up. Paths are built with [`GtPdfwPathBuilder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPathBuilder.class.st) from moves, lines, cubic curves and rectangles; transforms are [`GtPdfwMatrix`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwMatrix.class.st) values; colours are Pharo colours, and their alpha reaches the file through graphics-state objects.

## Text, images and forms
[`font:size:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageBuilder.class.st#L95) chooses a face and a size, and [`text:at:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageBuilder.class.st#L225) draws a string in the fill colour from a point on its baseline, as [`helloWorldScript`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwTextExamples.class.st#L165) does. [`image:in:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageBuilder.class.st#L119) places an image in a rectangle: a [`GtPdfwRasterImage`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwRasterImage.class.st) made from a Pharo form or from PNG bytes, or a [`GtPdfwJpegImage`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwJpegImage.class.st), whose bytes go into the file unchanged. A [`GtPdfwForm`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwForm.class.st), made with [`bounds:do:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwForm.class.st#L25), holds commands that are written once and drawn wherever [`form:transform:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageBuilder.class.st#L100) places them; [`formUsedTwice`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwImageExamples.class.st#L96) draws one form three times on two pages.

## Groups, links and destinations
A group saves the graphics state, applies a transform and an optional clip, and restores the state when it ends. A link is a rectangle of the page whose target is a web address or a named destination; a destination names a place on the current page. A link or an outline item that leads to a destination never defined, and a second definition of a name, become problems of the document instead of errors.

## Long documents
A script keeps all its commands. A [`GtPdfwPageSource`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageSource.class.st) produces the commands of a page only once the previous page has been taken, so a long drawing-level document has a single page in memory at a time. A subclass answers the commands of each page ([`commandsOfPage:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageSource.class.st#L31)), as [`GtPdfwExamplesPageSource`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwExamplesPageSource.class.st) does. The page source is itself the command source of an execution or of a [`GtPdfwPlayer`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPlayer.class.st), and [`runOf:toFile:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwExecution.class.st#L47) writes it to a file.

## What one command wrote
The snippet below answers the command record that wrote byte 100 of the shapes page: the second blue rectangle. Its Bytes view, which opens from the tab next to Commands and Preview, highlights the comment line and the operators of that fill inside the whole page content.

```smalltalk
GtPdfwExecutionExamples new provenanceOfShapesBytes recordAt: 100
```

## The state tracker
A state operator is written only when the value in effect changes. The tracker knows the colours, alphas, stroke style and font in effect; the start of a group pushes them and its end pops them. In the shapes page, the fill that follows the red rotated square writes no colour operator, because the end of its group brought the blue back. The execution's Commands view shows the operators each command wrote.


| Index | Command | Bytes | Operators | Objects |
| --- | --- | --- | --- | --- |
| 1 | begin page 595.2756 841.8898 | 1 to: 0 |  |  |
| 2 | fill rect 72 700 100 50 rgb 0 0 1 | 1 to: 66 | rg re f |  |
| 3 | fill rect 200 700 100 50 rgb 0 0 1 | 67 to: 125 | re f |  |
| 4 | group matrix 0.866 0.5 -0.5 0.866 300 300 | 126 to: 205 | q cm |  |
| 5 | fill rect 0 0 50 50 rgb 1 0 0 | 206 to: 263 | rg re f |  |
| 6 | end group | 264 to: 279 | Q |  |
| 7 | fill rect 72 600 100 50 rgb 0 0 1 | 280 to: 336 | re f |  |
| 8 | group matrix 1 0 0 1 0 0 clip rect 72 400 100 100 | 337 to: 414 | q re W n |  |
| 9 | fill path 4 segments rgb 0 0 1 | 415 to: 482 | m l l h f |  |
| 10 | end group | 483 to: 499 | Q |  |
| 11 | stroke path 3 segments rgb 0 0 0 width 2 dash \[6 3\] 0 | 500 to: 619 | w d m l c S |  |
| 12 | fill rect 300 600 100 100 rgb 1 0 0 alpha 0.498 | 620 to: 710 | gs rg re f |  |
| 13 | fill rect 300 450 100 100 rgb 0 0 1 | 711 to: 789 | gs rg re f |  |
| 14 | link 72 700 100 50 to destination "start" | 790 to: 836 |  |  |
| 15 | destination "start" top 800 | 837 to: 869 |  |  |
| 16 | end page | 870 to: 869 |  | 4 Content, 5 ExtGState, 6 ExtGState, 7 Annotation, 3 Page |
| next | no command |  |  |  |


## Errors and problems
A command in the wrong place, such as a fill outside a page or the end of a group that was never opened, stops the execution with a [`GtPdfwCommandError`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCommandError.class.st). A fill, a stroke or a clip cannot be made from a path that is empty or that does not begin with a move or a rectangle: that raises a [`GtPdfwWriterError`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwWriterError.class.st). Problems are for what the writer can still do with a documented fallback; errors are for misuse.

