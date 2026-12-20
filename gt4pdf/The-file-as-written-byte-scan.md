## Reading from start to end
[`GtPdfiScanner`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiScanner.class.st) does not trust the cross-reference data of a file. It walks the bytes from the first to the last and recognises one top-level construct at a time: the header, an object, an xref table, a trailer, a `startxref`, an end-of-file marker, whitespace and comments. An object is parsed completely, stream data included, before the walk moves on, so bytes inside a stream are never mistaken for a keyword.

## Segments
Each byte of the file belongs to exactly one segment, and the segments are listed in file order. Bytes that match no construct form an unrecognized segment with a finding, and the walk goes on. The scan therefore never fails: a damaged file is the one most worth inspecting, so whatever cannot be read is described instead of stopping the reading.

## Revisions
An incremental update appends objects, a new xref section and a new trailer after the previous end-of-file marker. The scan cuts the file into revisions at those markers. An object number may be defined in several revisions; the latest definition is the one that counts. Fixture f3 is f2 updated once: its second revision replaces the page object and adds a content stream.


| Index | Range | Objects | Xref | startxref | Trailer |
| --- | --- | --- | --- | --- | --- |
| 1 | \[0, 654) | 5 | table @472 | startxref \[635, 648) -\> 472 | \<\< /Size 6 /Root 1 0 R \>\> |
| 2 | \[654, 978) | 2 | table @862 | startxref \[959, 972) -\> 862 | \<\< /Size 7 /Root 1 0 R /Prev 472 \>\> |


## Cross-reference tables and streams
A classic xref table has one fixed-width row per object. Newer files may instead store their cross-reference data in a compressed xref stream, and keep objects inside object streams. The scan decodes both itself, Flate and PNG predictors included, and an object found inside an object stream gets a range in the decoded bytes of that stream. Fixture f6 has no xref table at all: its xref stream points into an object stream.


| Kind | Offset | Entries | Prev | Revision | Consistent |
| --- | --- | --- | --- | --- | --- |
| stream | 375 | 7 | null | 1 | true |


## Checks
Every entry is compared with the objects the walk actually found. An offset that does not start its object, a `startxref` or `/Prev` that leads to no xref section, xref rows of an unusual width, a stream whose `/Length` does not reach its `endstream`: each becomes a finding with the bytes concerned. The table of objects is built from what was found, not from the offsets, so it stays usable when the offsets are wrong.

Showcase: [Showcase 10: Re-saved: compressed, with object streams](Showcase-10-Re-saved-compressed-with-object-streams). Next: [Filters, encoded images and block balance](Filters-encoded-images-and-block-balance).

