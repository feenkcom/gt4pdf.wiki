## What changed
A shows the text in a simple TrueType font that embeds the whole font file, with one-byte codes and a widths array. B shows the same text in a Type0 font with a subset tag: its file holds only the glyphs used, its codes are two-byte glyph ids, and it has its own widths and a ToUnicode map. The pages look identical, yet every string has other bytes.

## Why it happens
The same text was written with another way of embedding its font.

## Look at

Changed glyphs of a changed `Tj`: the same glyphs, reached through different codes.

![GtPdfiShowcaseExamples>>#fontSubsetChangedText](images/Showcase-12-Full-font-vs-subset-1.png)

Widths of A's font, from its widths array.

![GtPdfiShowcaseExamples>>#fontSubsetFontA](images/Showcase-12-Full-font-vs-subset-2.png)

Widths of B's font, taken from its CID descendant.

![GtPdfiShowcaseExamples>>#fontSubsetFontB](images/Showcase-12-Full-font-vs-subset-3.png)

Glyphs used by B's font: two-byte codes with their characters.

![GtPdfiShowcaseExamples>>#fontSubsetFontB](images/Showcase-12-Full-font-vs-subset-4.png)

Without mutool, the object and content differences remain, but glyphs come from the renderer, so the changed glyphs and the glyphs used cannot be shown.

Explained in [Document structure](Document-structure).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '12-font-subset-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '12-font-subset-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

