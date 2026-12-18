## What changed
The same opening-hours page is written twice, with two and with four decimals for every computed value: the centred title, the right-aligned hours, the word spacing of a justified paragraph and a frame. The content diff rounds numbers to three decimals, so values that still differ after rounding become changed operations, each moving its text by a few thousandths of a point.

## Why it happens
The same page was written with another number precision.

## Look at

Operand differences of a changed `Td`: the operands differ in the third decimal.

![GtPdfiShowcaseExamples>>#numberPrecisionMovedText](images/Showcase-13-Number-precision-2-vs-4-decimals-1.png)

Movement: the line origin in A and in B, a few thousandths of a point apart.

![GtPdfiShowcaseExamples>>#numberPrecisionMovedText](images/Showcase-13-Number-precision-2-vs-4-decimals-2.png)

Without mutool, the changed operations are the same, and the movement is given in user space.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '13-number-precision-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '13-number-precision-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

