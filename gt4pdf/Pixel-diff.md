When both pages have a raster of the same size, [`GtPdfiPixelDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiPixelDiff.class.st) compares them pixel by pixel and answers the cells of a fixed grid that contain at least one differing pixel. Otherwise, for instance without mutool or when the sizes differ, the page diff has a [`GtPdfiNoPixelDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiNoPixelDiff.class.st) that says why.

The pixel diff shows what a reader would notice, whatever the operations say: a change that moves nothing visible gives no cells, while a page that was rewritten throughout may differ only along a few anti-aliased edges.

A differing cell opens as a [`GtPdfiCellDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiCellDiff.class.st): both cells and their difference, enlarged side by side, the list of its differing pixels with their colours in A and B, and the cell in the context of both pages.

Rendered by mutool, the f8 files differ where their square turns from blue to red. The snippet below needs mutool; without it, the view explains that there is no pixel diff.

![GtPdfiDiffExamples>>#f8PixelDiff](images/Pixel-diff-1.png)

Showcase: [Showcase 04: Typo fixed](Showcase-04-Typo-fixed). Next: [Operation types and change categories](Operation-types-and-change-categories).

