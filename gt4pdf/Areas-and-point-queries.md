## Areas
Every actual unit has an area in device space: the bounding box of a path, image or image-mask event, and for a glyph the box that its advance and a fixed height around the baseline span, transformed by the glyph's matrix. A shading covers the page. The area of an owner is the union of the areas of its units; the diffs outline changes on these areas.

## Point queries
A [`GtPdfiPointQuery`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiPointQuery.class.st) answers what is at a point of the page: the owners of every matched unit whose area contains it, topmost first, that is the one drawn last first. Unattributed units have no owner and do not answer. On the letter H of f2, the only owner is the `Tj` that shows Hi.

![GtPdfiAttributionExamples>>#f2PointQueryOnText](images/Areas-and-point-queries-1.png)

## The Rendered view
The Rendered view of a page ([`gtRenderedFor:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiPage.class.st#L182)) shows its raster, or its drawn geometry when it has none, with an overlay per kind of event that can be switched on and off. Clicking the page opens the point query of that point. The Rendered view of an operation highlights its own units on the page.

Showcase: [Showcase 09: Address block moved](Showcase-09-Address-block-moved). Next: [Findings](Findings).

