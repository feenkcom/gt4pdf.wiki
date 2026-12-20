## What changed
The same opening-hours page is written twice, with two and with four decimals for every computed value: the centred title, the right-aligned hours, the word spacing of a justified paragraph and a frame. The content diff rounds numbers to three decimals, so values that still differ after rounding become changed operations, each moving its text by a few thousandths of a point.

## Why it happens
The same page was written with another number precision.

## Look at

Operand differences of a changed `Td`: the operands differ in the third decimal.


| Name | A | B | Δ | Meaning |
| --- | --- | --- | --- | --- |
| tx | 112.48 | 112.485 | 0.005 | horizontal offset from the start of the current line (text space) |
| ty | 540 | 540 | 0 | vertical offset from the start of the current line (text space, upwards) |


Movement: the line origin in A and in B, a few thousandths of a point apart.


| Property | Value |
| --- | --- |
| Line origin after A | (112.48, 55) (device space) |
| Line origin after B | (112.485, 55) (device space) |
| Move (B - A) | (0.005, 0) |
| Positioned text in A | Opening hours from 1 April |
| Positioned text in B | Opening hours from 1 April |
| Same positioned text | true |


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

