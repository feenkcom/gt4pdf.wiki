## What changed
A one-page guide with the house rules of a community hall gets a new paragraph after its second one. The paragraphs below it move down, the last one no longer fits and goes to a new second page, and the footer now counts two pages.

## Why it happens
Adding text in the middle of a document is how its number of pages usually grows.

## Look at

Pages: the first page differs, the second exists only in B.


| Page | Status |
| --- | --- |
| 1 | 9 -\> 9 blocks: 6 changed, 3 same; 357 differing cells |
| 2 | only in B (06-paragraph-new-page-b.pdf) |


Rendered view of the missing page: the page that B adds.

![GtPdfiShowcaseExamples>>#paragraphNewPageMissingPage](images/Showcase-06-Paragraph-inserted-text-flows-to-a-new-page-1.png)

Block changes of the first page: how the shifted paragraphs are paired, partly as changed text.


| Change | A | B | Differing operations |
| --- | --- | --- | --- |
| same | operations 0-5: BT /F2 14 Tf 16 TL 50 540 Td \<5573696e672074686520636f6d6d756e6974792068616c6... | operations 0-5: BT /F2 14 Tf 16 TL 50 540 Td \<5573696e672074686520636f6d6d756e6974792068616c6... | 0 |
| same | operations 6-17: BT /F1 11 Tf 15 TL 50 510 Td \<54686520636f6d6d756e6974792068616c6c2063616e206... | operations 6-17: BT /F1 11 Tf 15 TL 50 510 Td \<54686520636f6d6d756e6974792068616c6c2063616e206... | 0 |
| same | operations 18-29: BT /F1 11 Tf 15 TL 50 440 Td \<546865206d61696e20726f6f6d207365617473207570207... | operations 18-29: BT /F1 11 Tf 15 TL 50 440 Td \<546865206d61696e20726f6f6d207365617473207570207... | 0 |
| changed | operations 30-41: BT /F1 11 Tf 15 TL 50 370 Td \<4e6f697365206d757374206265206b65707420746f20612... | operations 30-41: BT /F1 11 Tf 15 TL 50 370 Td \<53696e6365204a616e756172792c206120706f727461626... | 4 |
| changed | operations 42-51: BT /F1 11 Tf 15 TL 50 300 Td \<506c65617365207265706f727420616e792064616d61676... | operations 42-53: BT /F1 11 Tf 15 TL 50 300 Td \<4e6f697365206d757374206265206b65707420746f20612... | 5 |
| changed | operations 52-61: BT /F1 11 Tf 15 TL 50 245 Td \<5468652068616c6c20697320636c65616e6564206576657... | operations 54-63: BT /F1 11 Tf 15 TL 50 230 Td \<506c65617365207265706f727420616e792064616d61676... | 4 |
| changed | operations 62-69: BT /F1 11 Tf 15 TL 50 190 Td \<4b657973206172652068616e646564206f7574206279207... | operations 64-73: BT /F1 11 Tf 15 TL 50 175 Td \<5468652068616c6c20697320636c65616e6564206576657... | 5 |
| changed | operations 70-79: BT /F1 11 Tf 15 TL 50 150 Td \<47726f75707320746861742077616e7420746f2068616e6... | operations 74-81: BT /F1 11 Tf 15 TL 50 120 Td \<4b657973206172652068616e646564206f7574206279207... | 5 |
| changed | operations 80-85: BT /F1 8 Tf 10 TL 330 30 Td \<506167652031206f662031\> Tj ET | operations 82-87: BT /F1 8 Tf 10 TL 330 30 Td \<506167652031206f662032\> Tj ET | 1 |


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

