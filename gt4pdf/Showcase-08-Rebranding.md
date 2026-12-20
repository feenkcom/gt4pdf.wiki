## What changed
A one-page events programme gets a new visual identity. Its logo, a generated image, becomes another image of another size, placed by a new `cm`. The headings turn from dark blue Helvetica-Bold into a green, embedded Source Sans Pro Bold at a larger size, while the body text stays as it was.

## Why it happens
New branding replaces logo, colours and heading typeface while the wording stays.

## Look at

Colour difference of the first changed `rg`: both fill colours with their swatches.


| Document | Side | Colour space | Components | Swatch |
| --- | --- | --- | --- | --- |
| A | fill | DeviceRGB | \[0.12d 0.27d 0.63d\] | ![](images/Showcase-08-Rebranding-1.png) |
| B | fill | DeviceRGB | \[0.08d 0.47d 0.35d\] | ![](images/Showcase-08-Rebranding-2.png) |


Font difference of the first changed `Tf`: another font resource at another size.


| Document | Resource | Base font | Subtype | Object | Size |
| --- | --- | --- | --- | --- | --- |
| A | /F2 | Helvetica-Bold | Type1 | 4 | 16 |
| B | /F3 | SourceSansPro-Bold | TrueType | 7 | 19 |


Fonts of B: the new embedded font next to the fonts that B keeps from A.


| Object | Subtype | Base font | Encoding | Embedded | Type0 parent | Pages |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | Type1 | Helvetica | /WinAnsiEncoding | false |  | 1 |
| 4 | Type1 | Helvetica-Bold | /WinAnsiEncoding | false |  | 1 |
| 7 | TrueType | SourceSansPro-Bold | /WinAnsiEncoding | true |  | 1 |


Images of B: the new logo.


| Object | Size | Bits | Colour space | Filter | Pages |
| --- | --- | --- | --- | --- | --- |
| 8 | 96x60 | 8 | /DeviceRGB | /FlateDecode | 1 |


Without mutool, the object, colour and font differences remain, but there is no raster and no pixel diff.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '08-rebranding-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '08-rebranding-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

