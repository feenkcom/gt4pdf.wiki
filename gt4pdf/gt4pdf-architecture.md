## Two readings of one file
gt4pdf reads every file twice. [`GtPdfiScanner`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiScanner.class.st) reads the bytes itself, from the first to the last, and answers a [`GtPdfiScan`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiScan.class.st): the file as it is written, with its revisions, segments, cross-reference sections and objects, each with its byte range. A backend reads the same bytes with a real PDF library and answers a [`GtPdfiDump`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDump.class.st): the file as a renderer sees it, after any repair, with its pages, their drawing events and, if asked, their rasters.

## The document
[`GtPdfiDocument`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDocument.class.st) joins the two readings. Its effective object table takes the value of each object from the backend and its place in the file from the scan, so every object opens at its bytes. Without a backend the scan alone fills the table. Below, the Objects view of fixture f2 lists each object with its kind, size, byte range and revision.

![GtPdfiDocumentExamples>>#f2Document](images/gt4pdf-architecture-1.png)

From that table the document derives its structure (pages, resources, fonts, XObjects, annotations), the operations of every content stream with the graphics state around each of them, the attribution of rendered marks to operations, and the findings of every layer.

[`GtPdfiDocumentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDocumentDiff.class.st) sits on top of two documents and compares them, without changing either.

## Packages
- `GtPdfi-Model`: the model and all its views.
- `GtPdfi-Mutool`: the mutool backend, its runner, the extractor script and the places where mutool is looked for.
- `GtPdfi-Examples`: the examples, the access to the fixtures and the corpus check.

## The parts
The pages below follow the layers from the bytes upwards.

[The file as written: byte scan](The-file-as-written-byte-scan)

[Filters, encoded images and block balance](Filters-encoded-images-and-block-balance)

[The backend: dumps and mutool](The-backend-dumps-and-mutool)

[Document structure](Document-structure)

[Content streams and operators](Content-streams-and-operators)

[Rendering and attribution](Rendering-and-attribution)

[Areas and point queries](Areas-and-point-queries)

[Findings](Findings)

[Comparing two PDFs](Comparing-two-PDFs)

[Operation types and change categories](Operation-types-and-change-categories)

