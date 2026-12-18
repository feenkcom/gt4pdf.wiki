## What changed
A one-page guide with the house rules of a community hall gets a new paragraph after its second one. The paragraphs below it move down, the last one no longer fits and goes to a new second page, and the footer now counts two pages.

## Why it happens
Adding text in the middle of a document is how its number of pages usually grows.

## Look at

Pages: the first page differs, the second exists only in B.

![GtPdfiShowcaseExamples>>#paragraphNewPage](images/Showcase-06-Paragraph-inserted-text-flows-to-a-new-page-1.png)

Rendered view of the missing page: the page that B adds.

![GtPdfiShowcaseExamples>>#paragraphNewPageMissingPage](images/Showcase-06-Paragraph-inserted-text-flows-to-a-new-page-2.png)

Block changes of the first page: how the shifted paragraphs are paired, partly as changed text.

![GtPdfiShowcaseExamples>>#paragraphNewPagePageDiff](images/Showcase-06-Paragraph-inserted-text-flows-to-a-new-page-3.png)

Without mutool, the object diff, the missing page and the block changes stay the same, but no page is rendered and there is no pixel diff.

Explained in [Comparing two PDFs](Comparing-two-PDFs).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '06-paragraph-new-page-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '06-paragraph-new-page-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

