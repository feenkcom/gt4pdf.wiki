## What changed
In the letter of showcase 01, the misspelt word "caretkaer" becomes "caretaker". The word keeps its length and every line breaks where it did, so a single `Tj` changes and nothing else.

## Why it happens
A reader spots one wrong word and asks for that word alone to be fixed.

## Look at

Text difference of the changed `Tj`: the characters that differ between the two spellings.

![GtPdfiShowcaseExamples>>#typoFixChangedWord](images/Showcase-04-Typo-fixed-1.png)

Changed glyphs: only those characters outlined, on both pages at the same scale.

![GtPdfiShowcaseExamples>>#typoFixChangedWord](images/Showcase-04-Typo-fixed-2.png)

Cells side by side: the few cells around the word, in A, in B and as their difference.

![GtPdfiShowcaseExamples>>#typoFixPixelDiff](images/Showcase-04-Typo-fixed-3.png)

Without mutool, the changed `Tj` is still found, but its characters show as codes, and the last view has no pixel diff to show.

Explained in [Pixel diff](Pixel-diff).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '04-typo-fix-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '04-typo-fix-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

