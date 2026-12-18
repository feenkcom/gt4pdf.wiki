## Expected units
Walking the operations of a source together with its graphics state, gt4pdf lists what each operation should make the renderer emit: a fill and a stroke for a painted path, a glyph for every code shown, an image, a shading, a clip and the pop that later ends it. A form or an appearance adds its own units between a clip and its pop.

## Actual units
The drawing events of the backend, in the order the renderer emitted them, give the actual units: one per path, image or shading event, one per glyph of a text event, and one per pop of a clip.

## Alignment and owners
The two sequences of unit kinds are aligned with the Myers diff algorithm. Each matched pair gives the actual unit an owner: the operation that produced it, or the content source itself for a clip that the source adds around everything, such as a crop box or the frame of an appearance. In f2, the `b` operation owns the fill and the stroke of the rectangle, and the `Tj` owns both glyphs.

![GtPdfiAttributionExamples>>#f2Rendering](images/Rendering-and-attribution-1.png)

## What does not match
An actual unit left without a partner is unattributed; an expected unit left without one is unrendered. Each is counted per source in a finding. The common cause is an annotation that has no appearance: MuPDF draws an appearance of its own, and since no operator in the file stands for those marks, they cannot have an owner.

Showcase: [Showcase 01: Signature replaced](Showcase-01-Signature-replaced). Next: [Areas and point queries](Areas-and-point-queries).

