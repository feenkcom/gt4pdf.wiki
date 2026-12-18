## What changed
A justified French notice positions each word with a `Tm` of its own and draws it with a `TJ` of its own, in a subset font with two-byte codes. In A the elided words use a straight apostrophe, in B the typographic one, which B's layout kerns: those words get narrower, their lines are justified anew, and the later words of each such line shift by fractions of a point. The objects stay the same, as both fonts contain both apostrophes.

## Why it happens
An editor's smart quotes replace straight apostrophes in a finished text, and with word-by-word layout one narrower glyph shifts the rest of its line.

## Look at

Change categories: the words with an apostrophe changed their text, the words after them only moved.

![GtPdfiShowcaseExamples>>#typographicApostrophePageDiff](images/Showcase-02-Typographic-apostrophe-1.png)

Changes of the text moved category: each `Tm` that only places a word a little further.

![GtPdfiShowcaseExamples>>#typographicApostropheTextMoved](images/Showcase-02-Typographic-apostrophe-2.png)

Move map of one moved word: a displacement far below a pixel, drawn large enough to see.

![GtPdfiShowcaseExamples>>#typographicApostropheMovedWord](images/Showcase-02-Typographic-apostrophe-3.png)

Changed glyphs of the text changed category: only the apostrophes are outlined.

![GtPdfiShowcaseExamples>>#typographicApostropheTextChanged](images/Showcase-02-Typographic-apostrophe-4.png)

Without mutool, the categories are the same, but the characters are unknown, so texts show their codes, and the pictures have no raster.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '02-typographic-apostrophe-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '02-typographic-apostrophe-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

