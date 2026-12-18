## What changed
A checklist of six items loses its third item; the items after it are renumbered and move up by one line. Each number and each item text is a `BT` block of its own, at an absolute position.

## Why it happens
Taking an item out of a numbered list renumbers every item that follows it.

## Look at

Block changes: numbers that stayed in place match, item texts change in place, and the last number and text are deleted blocks. The diff describes operations, not what the editor intended.

![GtPdfiShowcaseExamples>>#listItemRemovedPageDiff](images/Showcase-07-List-item-removed-and-renumbered-1.png)

Side by side: both pages with every differing operation outlined.

![GtPdfiShowcaseExamples>>#listItemRemovedPageDiff](images/Showcase-07-List-item-removed-and-renumbered-2.png)

Without mutool, the block changes are the same, but the pages have no raster and there is no pixel diff.

Explained in [Content diff](Content-diff).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '07-list-item-removed-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '07-list-item-removed-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

