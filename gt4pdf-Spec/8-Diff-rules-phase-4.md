### 8.1 Noise rules (default set, each a class)
Trailer `/ID`; Info dictionary `/CreationDate`, `/ModDate`, `/Producer`, `/Creator`; the content of `/Type /Metadata` streams.
A diff with a noise rule omitted reports those differences.

### 8.2 Object diff
- Walk both documents from the trailer, following references. Paths: dictionary keys joined with `/`, array indexes appended as
  `[i]`, a stream's content as `#stream`; e.g. `trailer/Root/Pages/Kids[0]/Resources/Font/F1/BaseFont`.
- Visit each object once per document. When an object is reached again, record only "same object as &lt;first path&gt;" and do not
  descend. If one side records "same object as P" and the other side does not, or records a different P, that is a
  `GtPdfiChangedValue` (sharing changed) and neither side is descended further at that path.
- Do not descend into `/Parent` and `/P`; skip `/Contents` of page dictionaries (`/Type /Page`) entirely (pages' content is compared by
  the content diff, §8.4).
- References are followed transparently: a reference on one side and a direct value on the other are compared by the referenced value
  (indirection itself is not a difference). Object numbers are never compared.
- Compare kinds and values, kinds first: an integer and a real are different kinds, so `1` against `1.0` is a change (as
  `reference/objectdiff.py`, D-033); numbers of the same kind are equal within 1/1000; strings and names by bytes; booleans; arrays item by item (a missing item is
  added/removed); dictionaries key by key in sorted key order (a missing key is added/removed). A stream is compared twice: its
  decoded bytes (raw bytes if decoding failed; not for `/Type /Metadata` streams) are reported at `<path>#stream` when they differ,
  and its dictionary is then compared key by key at `<path>` like any dictionary (including `/Length` and `/Filter`). A stream on one
  side and a non-stream on the other is a changed value reported at `<path>#stream`, and the two values are still compared at `<path>`.
- `reference/objectdiff.py` implements this. Facts: f7, f8, f2→f4: 0 differences; f2→f3: `trailer/Prev` added (472) and `trailer/Size`
  changed (6 → 7); the corpus pairs in `corpus/pair-facts.json` (§11.3).

### 8.3 Myers
Classic Myers (1986) O(ND) shortest edit script, with this tie-break so results match the facts: on diagonal k at step d, take the
insertion (from k+1) when k = −d, or when k ≠ d and V[k−1] < V[k+1]; otherwise take the deletion (from k−1).
`reference/diffcheck.py` and `attribute.py` implement it.

### 8.4 Content diff (per page, by page index)
1. Operation key: the operand keys followed by the operator, separated by single spaces (e.g. `0 0 1 rg`, `<4869> Tj`, `/F1 12 Tf`).
   Numbers: round to 3 decimals, print in fixed notation without exponent, drop trailing zeros and a trailing `.`, print `-0` as `0`
   (e.g. `85.04000091` → `85.04`, `2` → `2`, `0.5` → `0.5`). Names as `/name`, strings as lowercase hex in `<…>`, arrays as `[` items `]`
   and dictionaries as `<<` keys and values `>>`, items separated by single spaces. An inline image's key follows the same rule with its
   operands from §7.1: e.g. `/W 8 /H 1 /IM true <aa> BI` (so a change of only the image data is detected).
2. Top-level blocks: `q…Q`, `BT…ET`, `BMC/BDC…EMC` (nesting counted), and every other top-level operation as its own block; an
   unbalanced block runs to the end. Block key = its operation keys joined by LF.
3. Myers on block keys. Then **moved**: for each deleted block (in order), the first unused inserted block with the same key →
   `GtPdfiMovedBlock`. Then **changed**: pair each remaining deleted block with the first remaining inserted block whose first operator
   is the same → `GtPdfiChangedBlock`, diffed by Myers on operation keys; within each run of consecutive non-same steps, pair each deleted
   operation with the first inserted operation of the same operator → `GtPdfiChangedOperation`; the rest are deleted/inserted operations.
   Remaining blocks are `GtPdfiDeletedBlock` / `GtPdfiInsertedBlock`. For counting (the pair facts of the corpus), the "deleted operations" of a
   diff are the deleted operations inside changed blocks plus all operations of deleted blocks; likewise for inserted operations;
   operations of moved blocks are counted in neither.
   Top-level blocks are found with one depth counter shared by all opener types (`q`, `BT`, `BMC`, `BDC` increment; `Q`, `ET`, `EMC`
   decrement), as `reference/diffcheck.py` does; the block tree of §5.6 is not used here.
4. Area of an operation in a document = its owner area (§7.7) in that document's rendering (`GtPdfiNoArea` if none); area of a block =
   union of its operations' areas. Each change answers its area in A and in B.
5. Pixel diff: only when both rasters exist with equal size: a pixel differs when any of R, G, B differs; compare in cells of 16×16
   pixels (cell (i, j) covers the pixels with 16i ≤ x < 16i+16 and 16j ≤ y < 16j+16); answer the cells containing at least one differing pixel.
   Otherwise `GtPdfiNoPixelDiff` with the reason.

Facts: f7 → 1 moved block, 0 differing cells at raster scale 1; f8 → 1 changed `rg`, 16 differing cells at raster scale 1 (i 0–3,
j 8–11); the corpus pairs in `corpus/pair-facts.json` (§11.3). The pixel facts need documents built with `GtPdfiMutoolBackend rasterScale: 1` from the
fixture `source.pdf`s (the fixture dumps have no rasters).

