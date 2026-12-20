## Four layers
A PDF is built in four layers. The **file syntax** is a sequence of numbered objects, cross-reference data that tells where each object starts, and a trailer; an incremental update appends a new revision at the end. The **document structure** is the tree of objects below the catalog: pages, their resources, fonts, images and annotations. Each page has **content streams**, a small postfix language in which operators such as `re`, `f`, `Tf` or `Tj` draw paths, images and text. Last, the **fonts** turn the bytes that a text operator shows into glyphs.

## One PDF
For one file, gt4pdf shows how its bytes divide into sections, every object with its byte range, every content-stream operator with its operands and its place in the file, and which operator produced which mark on the rendered page. The link works in both directions: from an operator to its marks, and from a point of the page to the operators that drew there. Whatever looks wrong becomes a finding. Below, the anatomy of fixture f2, a tiny file with a rectangle and the word Hi, lists its sections in file order.


| Offset | Length | Kind | Revision | Content |
| --- | --- | --- | --- | --- |
| 0 | 15 | header | 1 | %PDF-1.4 %âãÏÓ |
| 15 | 48 | object 1 | 1 | 1 0 obj \<\< /Type /Catalog /Pages 2 0 R \>\> endobj |
| 63 | 1 | ws | 1 |  |
| 64 | 56 | object 2 | 1 | 2 0 obj \<\< /Type /Pages /Kids \[3 0 R\] /Count 1 \>\> endobj |
| 120 | 1 | ws | 1 |  |
| 121 | 125 | object 3 | 1 | 3 0 obj \<\< /Type /Page /Parent 2 0 R /MediaBox \[0 0 200 200\] |
| 246 | 1 | ws | 1 |  |
| 247 | 127 | object 4 | 1 | 4 0 obj \<\<  /Length 77 \>\> stream q 1 0 0 rg 0 0 1 RG 2 w 20 |
| 374 | 1 | ws | 1 |  |
| 375 | 96 | object 5 | 1 | 5 0 obj \<\< /Type /Font /Subtype /Type1 /BaseFont /Helvetica |
| 471 | 1 | ws | 1 |  |
| 472 | 129 | xref | 1 | xref 0 6 0000000000 65535 f  0000000015 00000 n  0000000064 |
| 601 | 33 | trailer | 1 | trailer \<\< /Size 6 /Root 1 0 R \>\> |
| 634 | 1 | ws | 1 |  |
| 635 | 13 | startxref | 1 | startxref 472 |
| 648 | 1 | ws | 1 |  |
| 649 | 5 | eof | 1 | %%EOF |
| 654 | 1 | ws | none |  |


## Two PDFs
For two versions of a document, gt4pdf compares the object trees, the operations of each page and, when both pages are rendered, their pixels. It reports what changed and where on the page, and sorts the changed operations into categories such as text changed, text moved or colour changed. Below, the two files of fixture f8 differ only in the fill colour of a square, which changes from blue to red.

![GtPdfiDiffExamples>>#f8ContentDiff](images/What-gt4pdf-shows-1.png)

[gt4pdf architecture](gt4pdf-architecture) explains how this is built, and [Showcases](Showcases) shows realistic pairs of documents.

