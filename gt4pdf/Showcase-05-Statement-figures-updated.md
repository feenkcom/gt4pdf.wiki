## What changed
A one-page monthly statement of a club account is issued again for the following month. Each cell of its table is placed by its own `Tm`, and amounts and balances are right-aligned. Dates and figures change their text; an amount that gains digits also moves to stay aligned, while a date keeps its width and only changes its text.

## Why it happens
Each month the same template is filled with the new figures.

## Look at

Change categories: the cells whose text changed, apart from those that moved.

![GtPdfiShowcaseExamples>>#statementFiguresPageDiff](images/Showcase-05-Statement-figures-updated-1.png)

Move map of an amount that moved to stay right-aligned.

![GtPdfiShowcaseExamples>>#statementFiguresMovedAmount](images/Showcase-05-Statement-figures-updated-2.png)

Side by side (operations): one coloured layer per category on both pages.

![GtPdfiShowcaseExamples>>#statementFiguresPageDiff](images/Showcase-05-Statement-figures-updated-3.png)

Without mutool, the categories are the same, but texts show their codes and the pages have no raster.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '05-statement-figures-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '05-statement-figures-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

