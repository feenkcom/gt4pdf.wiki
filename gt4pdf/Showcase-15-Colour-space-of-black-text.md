## What changed
The same notice sets its black in different ways. A uses DeviceRGB for everything. B uses DeviceGray for the body and the rule, and for the heading an ICCBased colour space with a generated profile.

## Why it happens
The same black was written in other colour spaces.

## Look at

Operation changes: the RGB colour operations deleted and the gray and ICCBased ones inserted, since different operators are never paired.


| Change | Category | A | B |
| --- | --- | --- | --- |
| deleted | colour deleted | 1: 0 0 0 rg | none |
| inserted | colour inserted | none | 1: /CS0 cs |
| inserted | colour inserted | none | 2: 0 0 0 sc |
| deleted | colour deleted | 8: 0 0 0 rg | none |
| inserted | colour inserted | none | 9: 0 g |
| deleted | colour deleted | 19: 0 0 0 rg | none |
| inserted | colour inserted | none | 20: 0 g |
| deleted | colour deleted | 30: 0 0 0 RG | none |
| inserted | colour inserted | none | 31: 0 G |
| deleted | colour deleted | 37: 0 0 0 rg | none |
| inserted | colour inserted | none | 38: 0 g |


Colour of the first deleted colour operation, in A.


| State | Side | Colour space | Components | Swatch |
| --- | --- | --- | --- | --- |
| before | fill | DeviceGray | \[0\] | ![](images/Showcase-15-Colour-space-of-black-text-1.png) |
| after | fill | DeviceRGB | \[0 0 0\] | ![](images/Showcase-15-Colour-space-of-black-text-2.png) |


Colour of the first inserted colour operation, in B: the ICCBased colour space.


| State | Side | Colour space | Components | Swatch |
| --- | --- | --- | --- | --- |
| before | fill | DeviceGray | \[0\] | ![](images/Showcase-15-Colour-space-of-black-text-3.png) |
| after | fill | CS0 | \[0\] | ![](images/Showcase-15-Colour-space-of-black-text-4.png) |


Without mutool, the operation changes and the colours are the same; only the pages have no raster.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '15-colour-space-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '15-colour-space-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

