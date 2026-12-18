## What changed
A one-page booking confirmation is issued again with another person's signature. The signature is an indexed-colour image; in B it is another image, with another size and another palette. The `cm` that places it keeps its position but scales it differently, and the rest of the letter is identical.

## Why it happens
Templates often place the scanned signature of whoever signs as an image, so changing the signer swaps that image and its placement.

## Look at

Objects: every difference lies under the signature XObject, in the image stream and its palette.

![GtPdfiShowcaseExamples>>#signatureReplaced](images/Showcase-01-Signature-replaced-1.png)

Side by side: both pages fitted together, with the re-scaled signature outlined.

![GtPdfiShowcaseExamples>>#signatureReplacedPageDiff](images/Showcase-01-Signature-replaced-2.png)

Operand differences of the changed `cm`: the same translation, another scale.

![GtPdfiShowcaseExamples>>#signatureReplacedTransformChange](images/Showcase-01-Signature-replaced-3.png)

Pixel cells: the differing cells, all in a band around the signature.

![GtPdfiShowcaseExamples>>#signatureReplacedPageDiff](images/Showcase-01-Signature-replaced-4.png)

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

