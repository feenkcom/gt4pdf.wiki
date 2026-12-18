## What changed
A library upgrade turns pair kerning on. A shows each line with one `Tj`; B shows it with a `TJ` whose array tightens pairs such as To, Wa or AV. The producer string changes too.

## Why it happens
A newer version of the library that writes the file kerns letter pairs.

## Look at

Side by side (operations): each `Tj` deleted and each `TJ` inserted, since different operators are never paired.

![GtPdfiShowcaseExamples>>#kerningTjPageDiff](images/Showcase-11-Kerning-Tj-TJ-1.png)

Cells side by side: the kerned letters, shifted by fractions of a point.

![GtPdfiShowcaseExamples>>#kerningTjPixelDiff](images/Showcase-11-Kerning-Tj-TJ-2.png)

Without mutool, the deleted and inserted operations are the same, but there is no pixel diff for the second view.

Explained in [Content streams and operators](Content-streams-and-operators).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '11-kerning-tj-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '11-kerning-tj-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

