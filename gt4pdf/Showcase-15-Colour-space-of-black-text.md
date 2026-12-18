## What changed
The same notice sets its black in different ways. A uses DeviceRGB for everything. B uses DeviceGray for the body and the rule, and for the heading an ICCBased colour space with a generated profile.

## Why it happens
The same black was written in other colour spaces.

## Look at

Operation changes: the RGB colour operations deleted and the gray and ICCBased ones inserted, since different operators are never paired.

![GtPdfiShowcaseExamples>>#colourSpacePageDiff](images/Showcase-15-Colour-space-of-black-text-1.png)

Colour of the first deleted colour operation, in A.

![GtPdfiShowcaseExamples>>#colourSpaceColourA](images/Showcase-15-Colour-space-of-black-text-2.png)

Colour of the first inserted colour operation, in B: the ICCBased colour space.

![GtPdfiShowcaseExamples>>#colourSpaceColourB](images/Showcase-15-Colour-space-of-black-text-3.png)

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

