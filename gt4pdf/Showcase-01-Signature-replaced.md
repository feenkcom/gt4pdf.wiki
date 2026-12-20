## What changed
A one-page booking confirmation is issued again with another person's signature. The signature is an indexed-colour image; in B it is another image, with another size and another palette. The `cm` that places it keeps its position but scales it differently, and the rest of the letter is identical.

## Why it happens
Templates often place the scanned signature of whoever signs as an image, so changing the signer swaps that image and its placement.

## Look at

Objects: every difference lies under the signature XObject, in the image stream and its palette.


| Path | Change | A | B |
| --- | --- | --- | --- |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig\#stream | changed | 8960 bytes | 13440 bytes |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/ColorSpace\[2\] | changed | 15 | 11 |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/ColorSpace\[3\]\#stream | changed | 48 bytes | 36 bytes |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/ColorSpace\[3\]/Length | changed | 48 | 36 |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/Height | changed | 56 | 64 |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/Length | changed | 1179 | 1598 |
| trailer/Root/Pages/Kids\[0\]/Resources/XObject/Sig/Width | changed | 160 | 210 |


Side by side: both pages fitted together, with the re-scaled signature outlined.

![GtPdfiShowcaseExamples>>#signatureReplacedPageDiff](images/Showcase-01-Signature-replaced-1.png)

Operand differences of the changed `cm`: the same translation, another scale.


| Name | A | B | Δ | Meaning |
| --- | --- | --- | --- | --- |
| a | 120 | 150 | 30 | horizontal scale (1 = none; for an image: its width in pt) |
| b | 0 | 0 | 0 | rotation or skew (0 = none) |
| c | 0 | 0 | 0 | rotation or skew (0 = none) |
| d | 42 | 46 | 4 | vertical scale (1 = none; for an image: its height in pt) |
| e | 50 | 50 | 0 | horizontal translation (pt) |
| f | 182 | 182 | 0 | vertical translation (pt, upwards) |


Pixel cells: the differing cells, all in a band around the signature.

![GtPdfiShowcaseExamples>>#signatureReplacedPageDiff](images/Showcase-01-Signature-replaced-2.png)

Without mutool, the object differences and the changed `cm` remain, but the pages have no raster and there are no pixel cells.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '01-signature-replaced-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '01-signature-replaced-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

