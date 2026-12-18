## What changed
A single `Td` takes the recipient's address from the left margin over to the right side, into the window of an envelope. The new template also draws the footer, a rule and an address line, before the letter instead of after it.

## Why it happens
Envelope formats change, and a new template may reorder the drawing while the page looks the same.

## Look at

Block changes: the rule and the text of the footer are moved blocks.

![GtPdfiShowcaseExamples>>#addressMovedPageDiff](images/Showcase-09-Address-block-moved-1.png)

Move map of the address `Td`: a long move, drawn to scale.

![GtPdfiShowcaseExamples>>#addressMovedAddress](images/Showcase-09-Address-block-moved-2.png)

Pixel cells: the address in its old and its new place; the reordered footer adds none.

![GtPdfiShowcaseExamples>>#addressMovedPageDiff](images/Showcase-09-Address-block-moved-3.png)

Without mutool, the moved blocks and the moved `Td` are found the same way, but there is no pixel diff.

Explained in [Content diff](Content-diff).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '09-address-moved-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '09-address-moved-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

