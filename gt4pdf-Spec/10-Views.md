§C3 applies (spawning, null objects, `forward` views, `question:`). For GtPdfi in addition:
- every object that has a range (segments, indirect objects, values from the scan, operations, findings) has a **Source** view: the bytes
  of its range's source with that range highlighted and scrolled into view; `GtPdfiByteRange` itself has the same view. `GtPdfiFile`
  and `GtPdfiDecodedStream` show their whole content without highlight;
- every class below has the listed views (`<gtView>` methods) by the end of the phase given; add more only if useful.

| Object | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|
| `GtPdfiDocument` | Memory (§7.9, forward to the estimate's Parts, with the actions Estimate, which inspects the estimate, and Precise, which computes the measurement in a background process and inspects it when it is ready); Summary (name, size, version, backend, page/object/revision counts, whether the file is linearized, findings by severity); Anatomy (segments in file order: offset, length, kind, revision); Revisions; Objects (number, kind, size, range, revision, referrer count); Object tree from the trailer; Pages (raster thumbnails when rasters exist); Fonts; Images; Findings | | | |
| `GtPdfiFile`, `GtPdfiDecodedStream` | Hex (offset, hex, ASCII); Text (latin-1) | | | |
| `GtPdfiByteRange` | Source (its source's bytes with the range highlighted) | | | |
| `GtPdfiScan`, `GtPdfiRevision` | Segments; Xref; Trailer; Findings | | | |
| `GtPdfiXrefSection`, entries | Entries (number, kind, declared, target, drift) | | | |
| `GtPdfiIndirectObject` | Value tree (references open the referenced object); Source (bytes of the range, highlighted); Referrers; Location | | | |
| `GtPdfiValue` (direct values) | Value tree; Source (when the value has a range) | | | |
| `GtPdfiStream` | Raw; Decoded (text or hex); Filters; Image (decided from the filter chain, without decoding: when its last filter is an image filter, forward to the Image view of its `GtPdfiEncodedImageData`, which is its decoded data for a scanned stream and, for a backend stream, whose decoded bytes are image samples, is decoded from the raw bytes (MuPDF has decrypted them) by the scanner's decoder only when the view is shown; when decoding failed, an explanatory text with the reason, which names the filter; otherwise an explanatory text) | | | |
| `GtPdfiEncodedImageData` | Summary (image filter, decode parameters, encoded bytes); Image (`/DCTDecode`: the JPEG through `ImageReadWriter formFromStream:`, or an explanatory text for bytes it cannot read, for which it signals `UnrecognizedImageFormatError`, which is no `Error`; the other image filters: an explanatory text); Hex; Text | | | |
| `GtPdfiPage` | Summary; Memory (§7.9, forward to the measurement's Parts, with the action Measurement that inspects it); Raster (the backend raster, no overlays); Resources (with inheritance); Boxes (drawn as rectangles); Annotations; Findings | Operations; Structure (block tree, form invocations nested) | Rendered (raster with toggleable overlays per event kind; click → `GtPdfiPointQuery`); Text (glyphs with owner) | |
| `GtPdfiFont` | Summary (subtype, base font, encoding as data, embedded or not); Used by (pages) | Codespace; Widths; Text map (§7.8: one row per entry of `codeTexts`: code, text, Unicode, origin) | Glyphs used (code, unicode, count) | |
| `GtPdfiImageXObject`, `GtPdfiFormXObject`, `GtPdfiAnnotation` | Summary; Used by / appearance | Form: Operations | | |
| `GtPdfiContentSource`, blocks | | Operations (index, offset, operator, operands, family); Source text with operation highlight; Blocks | | |
| `GtPdfiOperation` | | Source (in context, highlighted); Graphics state (before/after); Explanation (one sentence from operator and operands, e.g. "re 85 808 312 25: rectangle at …") | Rendered (its units highlighted, zoomed to its area); Events | |
| `GtPdfiPageDump`, `GtPdfiSourceDump` | Summary (all fields); Events (index, kind, bbox, details); Operator names (source dumps) | | | |
| Events, `GtPdfiGlyph` | Geometry (all fields; text events list their glyphs) | | Rendered (highlight); Owner | |
| `GtPdfiRendering`, `GtPdfiAttribution` | | | Raster; Events; Matched pairs; Unattributed; Unrendered | |
| `GtPdfiPointQuery` | | | Owners, topmost first | |
| `GtPdfiDocumentDiff` | | | | Summary; Memory (§7.9, forward to the estimate's Parts, with the actions Estimate, which inspects the estimate, and Precise, which computes the measurement in a background process and inspects it when it is ready); Objects (path differences); Pages; Page changes (priority 31, one row per page diff: page; operations `<A count> -> <B count>`; the non-zero counts of changed, deleted and inserted operations and moved blocks, or `no change`; the change categories `<name> <count>` joined by `, `; the first three changed text-showing operations as `<A text> -> <B text>` joined by `; `, then `; … (<count>)` when there are more; a page in only one document shows its description under operations); Noise rules |
| `GtPdfiMemoryEstimate`, `GtPdfiMemoryMeasurement` | | | | Summary (objects, size, bytes; for an estimate the pages sampled); Parts (part, source, objects, size, % of the bytes; items spawn the part); By source (objects, size, % per source); Classes (class, instances, size, %, merged over the parts); an estimate also Precise (forward to the measurement's Parts, computed when it is opened, with the action Measurement that computes the measurement in a background process and inspects it) |
| `GtPdfiMemoryPart` | | | | Classes (class, instances, size, %). Sizes are KiB below 1 MiB and MiB above, with one decimal |
| `GtPdfiPageDiff`, `GtPdfiContentDiff` | | | | Side by side (both rasters with changed areas highlighted; from phase 5 scaled to fit, with a toggle per kind of difference and actions to open each page or the full-size panes, §14.6 D-058); Side by side (operations) (the same without the pixel cells, D-039; from phase 5 one layer per change category, §14.6 D-060); Block changes; Operation changes; Pixel cells |
| `GtPdfiFinding` | Description; Subject; Source (range highlighted) | | | |

Phase 5 adds the views of §14.4 (operation types), §14.5 (typed changes) and §14.6 (categories); they follow every rule above.

Column meanings: in the document's Objects view, *kind* is the value's kind (dictionary, stream, array, …) and *size* the length of its
range (empty when it has none). The Fonts view lists every font dictionary (`/Type /Font`, CIDFonts included, shown with their Type0
parent) and the Images view every image XObject (`/Subtype /Image`) of the effective table, each with the pages that use it. In phase 1
"uses" means reachable from the page's `/Resources`, directly or through the `/Resources` of form XObjects in them (no content
stream is read); from phase 2 on it is still the same reachability rule.

Rendered and Raster views: the raster `Form` from `GtPdfiRaster`; overlays at area × `raster.scale`. Spawn objects from elements with
`anElement phlow spawnObject: anObject`. Without a raster (e.g. fixtures, scale 0), draw the geometry (paths, glyph areas) on a blank
page of the page `bounds`.

