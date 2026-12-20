## Operation types
Every operation is an instance of the type its operator names: text showing, text positioning, text state, font, colour, transform, graphics state, ExtGState, path construction, path painting, clipping, XObject, inline image, shading, block delimiter, marked content, and a generic type for the rest. Each type adds views that say what the operation means: the text a `Tj` shows and its characters, the colour an `rg` sets with a swatch, the move a `Td` makes, the path a fill paints.

## Effect operations and effect areas
Most operations draw nothing themselves. Their effect operations are the drawing operations drawn with what they set: for a colour, the later drawing operations that use that colour, until an operation changes it again; for a path construction, the painting operation that ends the path. The effect area is the union of the areas of the effect operations, so a change to an `rg` or a `Tm` can be outlined on the page where it shows.

## Typed changes
A changed text-showing, text-positioning, colour or font operation has a change of its own class, with views to match: the characters that differ and their glyphs, how far the text moved, both colours, both fonts. Every changed operation also shows its operands side by side and both pages zoomed to the same window. The Move map draws a text move too small to see, with a close-up at true scale; in fixture f11, a `Td` places the second line two points lower.

![GtPdfiOperationTypeExamples>>#f11Movement](images/Operation-types-and-change-categories-1.png)

## Change categories
The differing operations of a content diff are grouped into categories named after the type and the kind of change, such as `text changed`, `text moved`, `colour inserted` or `structure inserted`. A category opens to its changes and to both pages with its operations outlined. Fixture f11 changes one operation of nearly every type.


| Category | Changes |
| --- | --- |
| graphics state changed | 2 |
| structure inserted | 2 |
| text style changed | 2 |
| colour changed | 1 |
| colour inserted | 1 |
| geometry changed | 1 |
| graphics state deleted | 1 |
| marked content changed | 1 |
| placed object changed | 1 |
| text changed | 1 |
| text inserted | 1 |
| text moved | 1 |
| text position inserted | 1 |
| text style inserted | 1 |
| transform changed | 1 |


## Layered pictures
The Side by side views show every difference at once: both pages scaled together to fit, each kind of difference a coloured layer with its own toggle, and actions that open page A, page B, both pages at full size, or the fitted picture again. The operations view of a content diff gives each category its own layer.

![GtPdfiOperationTypeExamples>>#f11ContentDiff](images/Operation-types-and-change-categories-2.png)

Showcase: [Showcase 02: Typographic apostrophe](Showcase-02-Typographic-apostrophe). Back to [gt4pdf architecture](gt4pdf-architecture).

