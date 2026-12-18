## Four layers
A PDF is built in four layers. The **file syntax** is a sequence of numbered objects, cross-reference data that tells where each object starts, and a trailer; an incremental update appends a new revision at the end. The **document structure** is the tree of objects below the catalog: pages, their resources, fonts, images and annotations. Each page has **content streams**, a small postfix language in which operators such as `re`, `f`, `Tf` or `Tj` draw paths, images and text. Last, the **fonts** turn the bytes that a text operator shows into glyphs.

## One PDF
For one file, gt4pdf shows how its bytes divide into sections, every object with its byte range, every content-stream operator with its operands and its place in the file, and which operator produced which mark on the rendered page. The link works in both directions: from an operator to its marks, and from a point of the page to the operators that drew there. Whatever looks wrong becomes a finding. Below, the anatomy of fixture f2, a tiny file with a rectangle and the word Hi, lists its sections in file order.

![GtPdfiDocumentExamples>>#f2Document](images/What-gt4pdf-shows-1.png)

## Two PDFs
For two versions of a document, gt4pdf compares the object trees, the operations of each page and, when both pages are rendered, their pixels. It reports what changed and where on the page, and sorts the changed operations into categories such as text changed, text moved or colour changed. Below, the two files of fixture f8 differ only in the fill colour of a square, which changes from blue to red.

![GtPdfiDiffExamples>>#f8ContentDiff](images/What-gt4pdf-shows-2.png)

[gt4pdf architecture](gt4pdf-architecture) explains how this is built, and [Showcases](Showcases) shows realistic pairs of documents.

