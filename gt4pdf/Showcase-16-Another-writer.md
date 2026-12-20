## What changed
The same short notice is made by two writers. A comes from the simple writer of the showcases folder, with simple TrueType fonts and justified lines. B comes from the HTML story layout of MuPDF, with the same fonts embedded as Type0, a clip, a `cm` and words placed one by one; it also has no Info dictionary and a `/Rotate` entry.

## Why it happens
Another writer produced the same document.

## Look at

Side by side: nearly every operation differs, yet the pages look alike.

![GtPdfiShowcaseExamples>>#otherWriterPageDiff](images/Showcase-16-Another-writer-1.png)

Pixel cells: what a reader would notice, small shifts in line breaks and glyph positions.

![GtPdfiShowcaseExamples>>#otherWriterPageDiff](images/Showcase-16-Another-writer-2.png)

Fonts of A: simple TrueType fonts.


| Object | Subtype | Base font | Encoding | Embedded | Type0 parent | Pages |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | TrueType | SourceSansPro-Regular | /WinAnsiEncoding | true |  | 1 |
| 8 | TrueType | SourceSansPro-Bold | /WinAnsiEncoding | true |  | 1 |


Fonts of B: Type0 fonts with their CID descendants.


| Object | Subtype | Base font | Encoding | Embedded | Type0 parent | Pages |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | Type0 | Source Sans Pro Bold | /Identity-H | true |  | 1 |
| 8 | CIDFontType2 | SourceSansPro-Bold | null | true | Type0 font Source Sans Pro Bold (object 3) | 1 |
| 9 | Type0 | Source Sans Pro Regular | /Identity-H | true |  | 1 |
| 14 | CIDFontType2 | SourceSansPro-Regular | null | true | Type0 font Source Sans Pro Regular (object 9) | 1 |


Without mutool, the object and operation differences remain, but there are no pixel cells.

Explained in [Comparing two PDFs](Comparing-two-PDFs).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '16-other-writer-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '16-other-writer-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

