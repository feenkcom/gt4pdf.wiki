Anything unusual that gt4pdf notices becomes a [`GtPdfiFinding`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiFinding.class.st): a byte the scan cannot place, an offset that misses its object, a repair by the backend, an unbalanced block, a mark that no operation explains. Every kind of finding is its own class, and each is raised once, by the layer that detects it first.

A finding has a severity (error, warning or info, each a class), a description, and a subject that opens: the segment, xref entry, object, operation, source or annotation concerned. Where the subject has a byte range, the finding's Source view shows those bytes.

Documents, scans, revisions, pages and content sources each have a Findings view. In fixture f4 every offset of the xref table is wrong: the scan reports each drifted entry and the bad `startxref`, and the backend reports that it repaired the file and the lines it printed while doing so.

![GtPdfiDocumentExamples>>#f4Document](images/Findings-1.png)

Next: [Comparing two PDFs](Comparing-two-PDFs).

