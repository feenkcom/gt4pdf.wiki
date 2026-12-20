Anything unusual that gt4pdf notices becomes a [`GtPdfiFinding`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiFinding.class.st): a byte the scan cannot place, an offset that misses its object, a repair by the backend, an unbalanced block, a mark that no operation explains. Every kind of finding is its own class, and each is raised once, by the layer that detects it first.

A finding has a severity (error, warning or info, each a class), a description, and a subject that opens: the segment, xref entry, object, operation, source or annotation concerned. Where the subject has a byte range, the finding's Source view shows those bytes.

Documents, scans, revisions, pages and content sources each have a Findings view. In fixture f4 every offset of the xref table is wrong: the scan reports each drifted entry and the bad `startxref`, and the backend reports that it repaired the file and the lines it printed while doing so.


| Severity | Kind | Description | Subject |
| --- | --- | --- | --- |
| error | XrefOffsetDrift | xref entry 1 0 in use @22: object 1 0 starts at 15 (drift 7) | 1 0 in use @22 |
| error | XrefOffsetDrift | xref entry 2 0 in use @71: object 2 0 starts at 64 (drift 7) | 2 0 in use @71 |
| error | XrefOffsetDrift | xref entry 3 0 in use @128: object 3 0 starts at 121 (drift 7) | 3 0 in use @128 |
| error | XrefOffsetDrift | xref entry 4 0 in use @254: object 4 0 starts at 247 (drift 7) | 4 0 in use @254 |
| error | XrefOffsetDrift | xref entry 5 0 in use @382: object 5 0 starts at 375 (drift 7) | 5 0 in use @382 |
| error | StartxrefMismatch | startxref 479: no xref section starts there | startxref \[635, 648) -\> 479 |
| warning | BackendRepaired | mutool repaired the document | PDF f4-broken-xref-offsets (655 bytes, 1 pages) |
| info | BackendMessage | syntax error: expected 'obj' keyword (6 0 ?) | PDF f4-broken-xref-offsets (655 bytes, 1 pages) |
| info | BackendMessage | warning: trying to repair broken xref | PDF f4-broken-xref-offsets (655 bytes, 1 pages) |
| info | BackendMessage | warning: repairing PDF document | PDF f4-broken-xref-offsets (655 bytes, 1 pages) |


Next: [Comparing two PDFs](Comparing-two-PDFs).

