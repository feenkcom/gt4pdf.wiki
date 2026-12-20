## What changed
The same notice is saved by another tool. A has an uncompressed content stream and a classic xref table. B compresses its content, keeps its dictionaries in an object stream and lists them in an xref stream.

## Why it happens
A different tool saved the same page.

## Look at

Objects: B's trailer is its xref stream's dictionary, so the entries of that stream appear as added; the content itself compares equal.


| Path | Change | A | B |
| --- | --- | --- | --- |
| trailer/DecodeParms | added | absent | \<\< /Predictor 12 /Columns 4 \>\> |
| trailer/Filter | added | absent | /FlateDecode |
| trailer/Index | added | absent | \[0 10\] |
| trailer/Length | added | absent | 41 |
| trailer/Size | changed | 8 | 10 |
| trailer/Type | added | absent | /XRef |
| trailer/W | added | absent | \[1 2 1\] |


Anatomy of A: objects, an xref table and a trailer.


| Offset | Length | Kind | Revision | Content |
| --- | --- | --- | --- | --- |
| 0 | 15 | header | 1 | %PDF-1.6 %âãÏÓ |
| 15 | 48 | object 1 | 1 | 1 0 obj \<\< /Type /Catalog /Pages 2 0 R \>\> endobj |
| 63 | 1 | ws | 1 |  |
| 64 | 56 | object 2 | 1 | 2 0 obj \<\< /Type /Pages /Kids \[6 0 R\] /Count 1 \>\> endobj |
| 120 | 1 | ws | 1 |  |
| 121 | 1037 | object 3 | 1 | 3 0 obj \<\< /Type /Font /Subtype /Type1 /BaseFont /Helvetica |
| 1158 | 1 | ws | 1 |  |
| 1159 | 1041 | object 4 | 1 | 4 0 obj \<\< /Type /Font /Subtype /Type1 /BaseFont /Helvetica- |
| 2200 | 1 | ws | 1 |  |
| 2201 | 675 | object 5 | 1 | 5 0 obj \<\< /Length 625 \>\> stream BT /F2 14 Tf 16 TL 50 540 T |
| 2876 | 1 | ws | 1 |  |
| 2877 | 135 | object 6 | 1 | 6 0 obj \<\< /Type /Page /Parent 2 0 R /MediaBox \[0 0 420 595\] |
| 3012 | 1 | ws | 1 |  |
| 3013 | 193 | object 7 | 1 | 7 0 obj \<\< /Title (Reading room closed) /Author (Showcase au |
| 3206 | 1 | ws | 1 |  |
| 3207 | 169 | xref | 1 | xref 0 8 0000000000 65535 f  0000000015 00000 n  0000000064 |
| 3376 | 121 | trailer | 1 | trailer \<\< /Size 8 /Root 1 0 R /Info 7 0 R /ID \[\<7EA3CEBA44E |
| 3497 | 1 | ws | 1 |  |
| 3498 | 14 | startxref | 1 | startxref 3207 |
| 3512 | 1 | ws | 1 |  |
| 3513 | 5 | eof | 1 | %%EOF |
| 3518 | 1 | ws | none |  |


Anatomy of B: an object stream and an xref stream instead.


| Offset | Length | Kind | Revision | Content |
| --- | --- | --- | --- | --- |
| 0 | 15 | header | 1 | %PDF-1.6 %âãÏÓ |
| 15 | 501 | object 5 | 1 | 5 0 obj \<\< /Filter /FlateDecode /Length 430 \>\> stream x·s QÐ |
| 516 | 1 | ws | 1 |  |
| 517 | 926 | object 8 | 1 | 8 0 obj \<\< /Type /ObjStm /N 6 /First 35 /Filter /FlateDecode |
| 1443 | 1 | ws | 1 |  |
| 1444 | 301 | object 9 | 1 | 9 0 obj \<\< /Type /XRef /Size 10 /Root 1 0 R /Info 7 0 R /ID |
| 1745 | 1 | ws | 1 |  |
| 1746 | 14 | startxref | 1 | startxref 1444 |
| 1760 | 1 | ws | 1 |  |
| 1761 | 5 | eof | 1 | %%EOF |
| 1766 | 1 | ws | none |  |


Without mutool, the object diff and both anatomies are the same, since they come from the scan.

Explained in [The file as written: byte scan](The-file-as-written-byte-scan).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '10-resaved-compressed-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '10-resaved-compressed-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

