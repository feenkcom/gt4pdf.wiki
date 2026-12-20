## What changed
In the letter of showcase 01, the misspelt word "caretkaer" becomes "caretaker". The word keeps its length and every line breaks where it did, so a single `Tj` changes and nothing else.

## Why it happens
A reader spots one wrong word and asks for that word alone to be fixed.

## Look at

Text difference of the changed `Tj`: the characters that differ between the two spellings.


```
A  Please return the keys to the caretkaer by Sunday at 11 am. If you need
B  Please return the keys to the caretaker by Sunday at 11 am. If you need

deleted   A 36  B     <6b> k U+006B -> none
inserted  A     B 37  none -> <6b> k U+006B
```


Changed glyphs: only those characters outlined, on both pages at the same scale.

![GtPdfiShowcaseExamples>>#typoFixChangedWord](images/Showcase-04-Typo-fixed-1.png)

Cells side by side: the few cells around the word, in A, in B and as their difference.


| i | j | A | B | Difference | Differing pixels | Largest difference |
| --- | --- | --- | --- | --- | --- | --- |
| 12 | 18 | ![](images/Showcase-04-Typo-fixed-2.png) | ![](images/Showcase-04-Typo-fixed-3.png) | ![](images/Showcase-04-Typo-fixed-4.png) | 4 | 169 |
| 13 | 18 | ![](images/Showcase-04-Typo-fixed-5.png) | ![](images/Showcase-04-Typo-fixed-6.png) | ![](images/Showcase-04-Typo-fixed-7.png) | 4 | 173 |
| 12 | 19 | ![](images/Showcase-04-Typo-fixed-8.png) | ![](images/Showcase-04-Typo-fixed-9.png) | ![](images/Showcase-04-Typo-fixed-10.png) | 38 | 231 |
| 13 | 19 | ![](images/Showcase-04-Typo-fixed-11.png) | ![](images/Showcase-04-Typo-fixed-12.png) | ![](images/Showcase-04-Typo-fixed-13.png) | 33 | 227 |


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

