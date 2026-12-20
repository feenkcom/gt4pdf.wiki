[`GtPdfiDocumentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDocumentDiff.class.st) compares two documents in three ways. The object diff walks both object trees from the trailer. Then each page is compared with the page of the same number: its content diff compares operations, and its pixel diff compares the two rasters. A page that exists on one side only is reported as missing on the other. The files of fixture f8 differ only in a colour, so their object diff is empty and their one page has a single changed operation.


| Property | Value |
| --- | --- |
| A | PDF f8-changed-a (464 bytes, 1 pages) |
| B | PDF f8-changed-b (464 bytes, 1 pages) |
| Objects | object diff: 0 differences |
| Page 1 | page 1: 3 -\> 3 blocks: 1 changed, 2 same; no pixel diff |
| Noise rules | anArray \[6 items\] (noise: the trailer /ID noise: /CreationDate of the Info dictionary noise: /ModDate of the Info dictionary noise: /Producer of the Info dictionary noise: /Creator of the Info dictionary noise: the content of /Type /Metadata streams) |


The Pages view lists the page diffs, each with its status.


| Page | Status |
| --- | --- |
| 1 | 3 -\> 3 blocks: 1 changed, 2 same; no pixel diff |


## Noise rules
Two exports of the same document differ in things nobody changed: the trailer `/ID`, the creation and modification dates, the producer and the creator of the Info dictionary, and the content of XMP metadata streams. Each of these is a [`GtPdfiNoiseRule`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiNoiseRule.class.st). The default rules hide them all, and a diff made with fewer rules shows what they hide. Noise rules concern the object diff only.

## The three comparisons

[Object diff](Object-diff)

[Content diff](Content-diff)

[Pixel diff](Pixel-diff)

Showcase: [Showcase 06: Paragraph inserted, text flows to a new page](Showcase-06-Paragraph-inserted-text-flows-to-a-new-page). Next: [Object diff](Object-diff).

