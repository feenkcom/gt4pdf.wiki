## Operations
[`GtPdfiContentTokenizer`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentTokenizer.class.st) splits the decoded bytes of a content source into operations: the operands gathered so far and the operator that closes them. Each operation keeps its byte range, so its Source view shows it in its stream. A page with several content streams is read as one source whose operations still point into their own streams, and an inline image is one operation from `BI` to `EI`. Fixture f2 draws a rectangle and the word Hi with the twelve operations below.


| Index | Offset | Operator | Operands | Family |
| --- | --- | --- | --- | --- |
| 0 | 0 | q |  | special graphics state |
| 1 | 2 | rg | 1 0 0 | colour |
| 2 | 11 | RG | 0 0 1 | colour |
| 3 | 20 | w | 2 | general graphics state |
| 4 | 24 | re | 20 20 100 50 | path construction |
| 5 | 40 | b |  | path painting |
| 6 | 42 | Q |  | special graphics state |
| 7 | 44 | BT |  | text object |
| 8 | 47 | Tf | /F1 12 | text state |
| 9 | 57 | Td | 20 150 | text positioning |
| 10 | 67 | Tj | \<4869\> | text showing |
| 11 | 75 | ET |  | text object |


## Operator families
Each operator belongs to a family: general and special graphics state, path construction, path painting, clipping, text objects, text state, text positioning, text showing, colour, shading, inline images, XObjects, marked content, compatibility and Type3 glyphs. Operators of one family share their parameters; where they act differently on the graphics state, each has its own class. A token outside the vocabulary becomes an operation of an unknown operator, not an error.

## Blocks and form invocations
`q`…`Q`, `BT`…`ET`, marked-content and compatibility sections nest into a tree of blocks. A closer that does not fit the innermost open block stays a plain operation in the tree. Balance is a separate question, answered for each kind on its own: interleaving marked content with a saved graphics state is common and correct, while a closer with nothing of its kind to close, or a block never closed, yields a finding ([Filters, encoded images and block balance](Filters-encoded-images-and-block-balance)). A `Do` of a form XObject becomes a form invocation holding the form's own operations, expanded to a limited depth so that a form drawing itself cannot loop. The blocks of f2 are a saved graphics state around the rectangle and a text object.


<table>
<tr><th width="260">Node</th><th width="255">Kind</th></tr>
<tr><td colspan="2"><details><summary><table align="right"><tr><td width="224" valign="top"><b>save block q...Q (operations 0-6)</b></td><td width="241" valign="top">block</td></tr></table></summary><table align="right"><tr><td colspan="2"><table align="right"><tr><td width="210" valign="top">1: 1 0 0 rg</td><td width="227" valign="top">operation (colour)</td></tr><tr><td width="210" valign="top">2: 0 0 1 RG</td><td width="227" valign="top">operation (colour)</td></tr><tr><td width="210" valign="top">3: 2 w</td><td width="227" valign="top">operation (general graphics state)</td></tr><tr><td width="210" valign="top">4: 20 20 100 50 re</td><td width="227" valign="top">operation (path construction)</td></tr><tr><td width="210" valign="top">5: b</td><td width="227" valign="top">operation (path painting)</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="2"><details><summary><table align="right"><tr><td width="224" valign="top"><b>text block BT...ET (operations 7-11)</b></td><td width="241" valign="top">block</td></tr></table></summary><table align="right"><tr><td colspan="2"><table align="right"><tr><td width="210" valign="top">8: /F1 12 Tf</td><td width="227" valign="top">operation (text state)</td></tr><tr><td width="210" valign="top">9: 20 150 Td</td><td width="227" valign="top">operation (text positioning)</td></tr><tr><td width="210" valign="top">10: &lt;4869&gt; Tj</td><td width="227" valign="top">operation (text showing)</td></tr></table></td></tr>
</table></details></td></tr>
</table>


## Codespace
The bytes a text operator shows are codes, not characters. A simple font uses one byte per code; a Type0 font follows its CMap, whose codespace ranges may mix codes of one and two bytes. [`GtPdfiCodespace`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiCodespace.class.st) splits a string into codes the way the PDF standard describes, so every code can be matched with a glyph.

## Graphics state
[`GtPdfiContentInterpreter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentInterpreter.class.st) computes the [`GtPdfiGraphicsState`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiGraphicsState.class.st) before and after every operation: transformation matrix, line style, colours, font and size, text and line matrices, spacing, render mode and clip depth. A form starts from the state of the operation that invokes it, and an appearance from the rectangle of its annotation. When a glyph width is unknown, the text positions that follow are marked approximate. Just before f2 fills and strokes its rectangle, the fill is red, the stroke blue and the line width 2.


| Property | Value |
| --- | --- |
| CTM | \[1 0 0 1 0 0\] |
| Line width | 2 |
| Line cap | 0 |
| Line join | 0 |
| Miter limit | 10 |
| Dash | \#() 0 |
| Rendering intent | RelativeColorimetric |
| Flatness | 1 |
| Stroke colour space | DeviceRGB |
| Stroke colour | anArray \[3 items\] (0 0 1) |
| Fill colour space | DeviceRGB |
| Fill colour | anArray \[3 items\] (1 0 0) |
| Font | missing font |
| Font name |  |
| Font size | 0 |
| Text matrix | \[1 0 0 1 0 0\] |
| Line matrix | \[1 0 0 1 0 0\] |
| Character spacing | 0 |
| Word spacing | 0 |
| Horizontal scaling | 100 |
| Leading | 0 |
| Rise | 0 |
| Render mode | 0 |
| Clip depth | 0 |
| Pending clip (W) | false |
| Pending text clip | false |
| Approximate | false |


## Cross-check
The operators that MuPDF reports for each page are compared with the tokenized ones, after the renames and omissions that the way MuPDF reports operators requires. Any difference is an error finding: the two readings would disagree about what the page does.

Showcase: [Showcase 11: Kerning: Tj → TJ](Showcase-11-Kerning-Tj-TJ). Next: [Rendering and attribution](Rendering-and-attribution).

