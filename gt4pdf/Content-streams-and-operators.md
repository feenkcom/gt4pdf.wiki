## Operations
[`GtPdfiContentTokenizer`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentTokenizer.class.st) splits the decoded bytes of a content source into operations: the operands gathered so far and the operator that closes them. Each operation keeps its byte range, so its Source view shows it in its stream. A page with several content streams is read as one source whose operations still point into their own streams, and an inline image is one operation from `BI` to `EI`. Fixture f2 draws a rectangle and the word Hi with the twelve operations below.

![GtPdfiContentExamples>>#f2PageContents](images/Content-streams-and-operators-1.png)

## Operator families
Each operator belongs to a family: general and special graphics state, path construction, path painting, clipping, text objects, text state, text positioning, text showing, colour, shading, inline images, XObjects, marked content, compatibility and Type3 glyphs. Operators of one family share their parameters; where they act differently on the graphics state, each has its own class. A token outside the vocabulary becomes an operation of an unknown operator, not an error.

## Blocks and form invocations
`q`…`Q`, `BT`…`ET`, marked-content and compatibility sections nest into a tree of blocks. A closer that does not fit the innermost open block stays a plain operation in the tree. Balance is a separate question, answered for each kind on its own: interleaving marked content with a saved graphics state is common and correct, while a closer with nothing of its kind to close, or a block never closed, yields a finding ([Filters, encoded images and block balance](Filters-encoded-images-and-block-balance)). A `Do` of a form XObject becomes a form invocation holding the form's own operations, expanded to a limited depth so that a form drawing itself cannot loop. The blocks of f2 are a saved graphics state around the rectangle and a text object.

![GtPdfiContentExamples>>#f2PageContents](images/Content-streams-and-operators-2.png)

## Codespace
The bytes a text operator shows are codes, not characters. A simple font uses one byte per code; a Type0 font follows its CMap, whose codespace ranges may mix codes of one and two bytes. [`GtPdfiCodespace`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiCodespace.class.st) splits a string into codes the way the PDF standard describes, so every code can be matched with a glyph.

## Graphics state
[`GtPdfiContentInterpreter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentInterpreter.class.st) computes the [`GtPdfiGraphicsState`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiGraphicsState.class.st) before and after every operation: transformation matrix, line style, colours, font and size, text and line matrices, spacing, render mode and clip depth. A form starts from the state of the operation that invokes it, and an appearance from the rectangle of its annotation. When a glyph width is unknown, the text positions that follow are marked approximate. Just before f2 fills and strokes its rectangle, the fill is red, the stroke blue and the line width 2.

![GtPdfiContentExamples>>#f2StateBeforeFill](images/Content-streams-and-operators-3.png)

## Cross-check
The operators that MuPDF reports for each page are compared with the tokenized ones, after the renames and omissions that the way MuPDF reports operators requires. Any difference is an error finding: the two readings would disagree about what the page does.

Showcase: [Showcase 11: Kerning: Tj → TJ](Showcase-11-Kerning-Tj-TJ). Next: [Rendering and attribution](Rendering-and-attribution).

