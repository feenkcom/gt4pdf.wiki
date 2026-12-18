## What changed
A one-page events programme gets a new visual identity. Its logo, a generated image, becomes another image of another size, placed by a new `cm`. The headings turn from dark blue Helvetica-Bold into a green, embedded Source Sans Pro Bold at a larger size, while the body text stays as it was.

## Why it happens
New branding replaces logo, colours and heading typeface while the wording stays.

## Look at

Colour difference of the first changed `rg`: both fill colours with their swatches.

![GtPdfiShowcaseExamples>>#rebrandingColourChange](images/Showcase-08-Rebranding-1.png)

Font difference of the first changed `Tf`: another font resource at another size.

![GtPdfiShowcaseExamples>>#rebrandingFontChange](images/Showcase-08-Rebranding-2.png)

Fonts of B: the new embedded font next to the fonts that B keeps from A.

![GtPdfiShowcaseExamples>>#rebrandingDocumentB](images/Showcase-08-Rebranding-3.png)

Images of B: the new logo.

![GtPdfiShowcaseExamples>>#rebrandingDocumentB](images/Showcase-08-Rebranding-4.png)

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

