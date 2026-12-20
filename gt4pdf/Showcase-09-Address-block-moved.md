## What changed
A single `Td` takes the recipient's address from the left margin over to the right side, into the window of an envelope. The new template also draws the footer, a rule and an address line, before the letter instead of after it.

## Why it happens
Envelope formats change, and a new template may reorder the drawing while the page looks the same.

## Look at

Block changes: the rule and the text of the footer are moved blocks.


| Change | A | B | Differing operations |
| --- | --- | --- | --- |
| same | operations 0-5: BT /F2 12 Tf 14 TL 50 540 Td \<48696c6c7369646520436f6d6d756e6974792048616c6c\>... | operations 13-18: BT /F2 12 Tf 14 TL 50 540 Td \<48696c6c7369646520436f6d6d756e6974792048616c6c\>... | 0 |
| same | operations 6-11: BT /F1 8 Tf 10 TL 50 526 Td \<31204d61726b6574205374726565742c204d696c6c62726f... | operations 19-24: BT /F1 8 Tf 10 TL 50 526 Td \<31204d61726b6574205374726565742c204d696c6c62726f... | 0 |
| changed | operations 12-21: BT /F1 10 Tf 12.5 TL 50 470 Td \<4d7320522e204c696e647176697374\> Tj T\* \<34204f... | operations 25-34: BT /F1 10 Tf 12.5 TL 250 482 Td \<4d7320522e204c696e647176697374\> Tj T\* \<34204... | 1 |
| same | operations 22-27: BT /F1 10 Tf 12.5 TL 290 420 Td \<3230204a616e756172792032303236\> Tj ET | operations 35-40: BT /F1 10 Tf 12.5 TL 290 420 Td \<3230204a616e756172792032303236\> Tj ET | 0 |
| same | operations 28-33: BT /F1 10 Tf 13 TL 50 390 Td \<44656172204d73204c696e6471766973742c\> Tj ET | operations 41-46: BT /F1 10 Tf 13 TL 50 390 Td \<44656172204d73204c696e6471766973742c\> Tj ET | 0 |
| same | operations 34-41: BT /F1 10 Tf 13 TL 50 366 Td \<5468616e6b20796f7520666f7220796f7572206c6574746... | operations 47-54: BT /F1 10 Tf 13 TL 50 366 Td \<5468616e6b20796f7520666f7220796f7572206c6574746... | 0 |
| same | operations 42-51: BT /F1 10 Tf 13 TL 50 332 Td \<57652061726520676c616420746f20636f6e6669726d207... | operations 55-64: BT /F1 10 Tf 13 TL 50 332 Td \<57652061726520676c616420746f20636f6e6669726d207... | 0 |
| same | operations 52-61: BT /F1 10 Tf 13 TL 50 285 Td \<506c656173652072657475726e20746865206b657973207... | operations 65-74: BT /F1 10 Tf 13 TL 50 285 Td \<506c656173652072657475726e20746865206b657973207... | 0 |
| same | operations 62-67: BT /F1 10 Tf 13 TL 50 234 Td \<4b696e6420726567617264732c\> Tj ET | operations 75-80: BT /F1 10 Tf 13 TL 50 234 Td \<4b696e6420726567617264732c\> Tj ET | 0 |
| same | operations 68-75: BT /F1 10 Tf 13 TL 50 174 Td \<416e6e6120426572676c756e64\> Tj T\* \<426f6f6b696e... | operations 81-88: BT /F1 10 Tf 13 TL 50 174 Td \<416e6e6120426572676c756e64\> Tj T\* \<426f6f6b696e... | 0 |
| moved | operations 76-82: q 0.6 G 0.5 w 50 40 m 370 40 l S Q | operations 0-6: q 0.6 G 0.5 w 50 40 m 370 40 l S Q | 0 |
| moved | operations 83-88: BT /F1 7 Tf 9 TL 50 30 Td \<48696c6c7369646520436f6d6d756e6974792048616c6c2c20... | operations 7-12: BT /F1 7 Tf 9 TL 50 30 Td \<48696c6c7369646520436f6d6d756e6974792048616c6c2c20... | 0 |


Move map of the address `Td`: a long move, drawn to scale.

![GtPdfiShowcaseExamples>>#addressMovedAddress](images/Showcase-09-Address-block-moved-1.png)

Pixel cells: the address in its old and its new place; the reordered footer adds none.

![GtPdfiShowcaseExamples>>#addressMovedPageDiff](images/Showcase-09-Address-block-moved-2.png)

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

