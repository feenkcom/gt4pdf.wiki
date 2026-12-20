[`GtPdfiObjectDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiObjectDiff.class.st) walks both documents from their trailers at the same time and follows references on both sides. Every value has a path of dictionary keys and array indexes, such as `trailer/Root/Pages/Count`, and each difference is reported at its path as an added, removed or changed value.

Object numbers are never compared: a reference and the value it names count as the same. An object met a second time is not walked again, and if the two sides share their objects differently, that is a change. Values are compared by kind first, so an integer and a real differ; numbers of one kind are equal within a small tolerance, strings and names compare by their bytes, and a stream compares its decoded bytes and then its dictionary.

Some entries are not followed: `/Parent` and `/P` lead back up the tree, and the `/Contents` of a page are left to the [Content diff](Content-diff). What the noise rules of [Comparing two PDFs](Comparing-two-PDFs) hide does not appear either.

Fixture f3 is f2 after one incremental update. Their object diff shows the `/Prev` entry the update added to the trailer and the larger `/Size`; the content stream the update appended is the content diff's business.


| Path | Change | A | B |
| --- | --- | --- | --- |
| trailer/Prev | added | absent | 472 |
| trailer/Size | changed | 6 | 7 |


Showcase: [Showcase 14: Only metadata differs](Showcase-14-Only-metadata-differs). Next: [Content diff](Content-diff).

