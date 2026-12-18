## What changed
A German house notice about new bicycle racks is laid out word by word, like the notice of showcase 02. In the correct B, the reference "§ 12" keeps its no-break space between the section sign and the number and is one word, with one `Tm` and one `TJ`. In A an ordinary space took its place: the reference splits into two words with an extra `Tm` and `TJ`, and two empty text operations remain behind "§". That line is justified again, so the words following the split shift.

## Why it happens
Copying a text through a form field or an editor that cleans up whitespace silently turns no-break spaces into ordinary ones.

## Look at

Operation changes: the changed `TJ`, with the deleted operations right beside it.

![GtPdfiShowcaseExamples>>#noBreakSpacePageDiff](images/Showcase-03-No-break-space-1.png)

Text difference of the changed `TJ`: "§" becomes "§ 12".

![GtPdfiShowcaseExamples>>#noBreakSpaceChangedWord](images/Showcase-03-No-break-space-2.png)

Changed glyphs of that `TJ`: the added characters outlined in B.

![GtPdfiShowcaseExamples>>#noBreakSpaceChangedWord](images/Showcase-03-No-break-space-3.png)

Move map of one of the words that moved.

![GtPdfiShowcaseExamples>>#noBreakSpaceMovedWord](images/Showcase-03-No-break-space-4.png)

Without mutool, the operation changes are the same, but texts show their codes and the pictures have no raster.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '03-no-break-space-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '03-no-break-space-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

