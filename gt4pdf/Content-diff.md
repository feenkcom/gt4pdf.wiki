[`GtPdfiContentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentDiff.class.st) compares the operations of one page in two documents. Each operation is reduced to a key: its operands in a normal form, numbers rounded to three decimals, followed by its operator, as in `0 0 1 rg`. Equal keys mean equal operations, whatever spacing or number format the file used.

The operations are grouped into top-level blocks: a `q`…`Q`, `BT`…`ET` or marked-content section, or one operation outside any of them. The blocks of the two pages are aligned with the Myers algorithm on their keys.

A deleted block whose key turns up among the inserted ones is a moved block. A remaining deleted block is paired with an inserted block that starts with the same operator, and the two are compared operation by operation; inside such a changed block, a deleted and an inserted operation with the same operator are paired as one changed operation. Everything else is deleted or inserted. Pairing by operator alone keeps the result deterministic, at the price that it describes operations, not intentions.

Every change answers its area in A and in B, so the Side by side views outline it on both pages. In fixture f7 the two coloured squares are drawn in the opposite order: one block moved, nothing else changed.


| Change | A | B | Differing operations |
| --- | --- | --- | --- |
| moved | operations 0-4: q 1 0 0 rg 10 10 50 50 re f Q | operations 5-9: q 1 0 0 rg 10 10 50 50 re f Q | 0 |
| same | operations 5-9: q 0 0 1 rg 100 100 50 50 re f Q | operations 0-4: q 0 0 1 rg 100 100 50 50 re f Q | 0 |


Showcase: [Showcase 07: List item removed and renumbered](Showcase-07-List-item-removed-and-renumbered). Next: [Pixel diff](Pixel-diff).

