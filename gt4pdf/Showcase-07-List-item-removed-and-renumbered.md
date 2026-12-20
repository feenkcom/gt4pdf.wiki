## What changed
A checklist of six items loses its third item; the items after it are renumbered and move up by one line. Each number and each item text is a `BT` block of its own, at an absolute position.

## Why it happens
Taking an item out of a numbered list renumbers every item that follows it.

## Look at

Block changes: numbers that stayed in place match, item texts change in place, and the last number and text are deleted blocks. The diff describes operations, not what the editor intended.


| Change | A | B | Differing operations |
| --- | --- | --- | --- |
| same | operations 0-5: BT /F2 14 Tf 16 TL 50 540 Td \<4265666f726520796f75206c65617665207468652068616... | operations 0-5: BT /F2 14 Tf 16 TL 50 540 Td \<4265666f726520796f75206c65617665207468652068616... | 0 |
| same | operations 6-11: BT /F1 10 Tf 13 TL 50 515 Td \<506c6561736520676f207468726f7567682074686973206... | operations 6-11: BT /F1 10 Tf 13 TL 50 515 Td \<506c6561736520676f207468726f7567682074686973206... | 0 |
| same | operations 12-16: BT /F2 10 Tf 60 485 Td \<312e\> Tj ET | operations 12-16: BT /F2 10 Tf 60 485 Td \<312e\> Tj ET | 0 |
| same | operations 17-21: BT /F1 10 Tf 78 485 Td \<537769746368206f666620746865207374616765206c696768747... | operations 17-21: BT /F1 10 Tf 78 485 Td \<537769746368206f666620746865207374616765206c696768747... | 0 |
| same | operations 22-26: BT /F2 10 Tf 60 463 Td \<322e\> Tj ET | operations 22-26: BT /F2 10 Tf 60 463 Td \<322e\> Tj ET | 0 |
| same | operations 27-31: BT /F1 10 Tf 78 463 Td \<436c6f736520616c6c2077696e646f77732c20696e636c7564696... | operations 27-31: BT /F1 10 Tf 78 463 Td \<436c6f736520616c6c2077696e646f77732c20696e636c7564696... | 0 |
| same | operations 32-36: BT /F2 10 Tf 60 441 Td \<332e\> Tj ET | operations 32-36: BT /F2 10 Tf 60 441 Td \<332e\> Tj ET | 0 |
| changed | operations 37-41: BT /F1 10 Tf 78 441 Td \<456d7074792074686520636f66666565206d616368696e6520616... | operations 37-41: BT /F1 10 Tf 78 441 Td \<50757420746865207461626c657320616e6420636861697273206... | 1 |
| same | operations 42-46: BT /F2 10 Tf 60 419 Td \<342e\> Tj ET | operations 42-46: BT /F2 10 Tf 60 419 Td \<342e\> Tj ET | 0 |
| changed | operations 47-51: BT /F1 10 Tf 78 419 Td \<50757420746865207461626c657320616e6420636861697273206... | operations 47-51: BT /F1 10 Tf 78 419 Td \<436865636b20746861742074686520656d657267656e637920657... | 1 |
| same | operations 52-56: BT /F2 10 Tf 60 397 Td \<352e\> Tj ET | operations 52-56: BT /F2 10 Tf 60 397 Td \<352e\> Tj ET | 0 |
| changed | operations 57-61: BT /F1 10 Tf 78 397 Td \<436865636b20746861742074686520656d657267656e637920657... | operations 57-61: BT /F1 10 Tf 78 397 Td \<4c6f636b207468652066726f6e7420646f6f7220616e642064726... | 1 |
| deleted | operations 62-66: BT /F2 10 Tf 60 375 Td \<362e\> Tj ET | no block | 5 |
| deleted | operations 67-71: BT /F1 10 Tf 78 375 Td \<4c6f636b207468652066726f6e7420646f6f7220616e642064726... | no block | 5 |


Side by side: both pages with every differing operation outlined.

![GtPdfiShowcaseExamples>>#listItemRemovedPageDiff](images/Showcase-07-List-item-removed-and-renumbered-1.png)

Without mutool, the block changes are the same, but the pages have no raster and there is no pixel diff.

Explained in [Content diff](Content-diff).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '07-list-item-removed-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '07-list-item-removed-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

