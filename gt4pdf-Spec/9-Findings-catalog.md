| Class | Severity | Raised by |
|---|---|---|
| `GtPdfiXrefOffsetDriftFinding` | Error | §6.9 |
| `GtPdfiStartxrefMismatchFinding` | Error | §6.9 |
| `GtPdfiMissingHeaderFinding` | Error | §6.1 |
| `GtPdfiMissingEofFinding` | Warning | §6.8 |
| `GtPdfiNonStandardXrefRowFinding` | Warning | §6.4 |
| `GtPdfiZeroOffsetXrefEntryFinding` | Info | §6.9 (one per xref section with in-use entries at offset 0) |
| `GtPdfiNonStandardStreamEolFinding` | Warning | §6.3 |
| `GtPdfiStreamLengthFinding` | Warning | §6.3 |
| `GtPdfiMalformedObjectFinding` | Warning | §6.3 |
| `GtPdfiUnrecognizedBytesFinding` | Warning | §6.1, §6.2 (one per unrecognized segment) |
| `GtPdfiBackendRepairedFinding` | Warning | dump `repaired` true |
| `GtPdfiBackendMessageFinding` | Info | one per distinct `run.json` stderr line (first occurrence; lines split as in §4.4), except the lines about a number the dump lists as missing (§4.4) |
| `GtPdfiBackendFailedFinding` | Error | §4.2, §4.4 (failed or rejected extraction, and one per entry of `failedPages`) |
| `GtPdfiObjectMismatchFinding` | Warning | an object only in the scan, only in the backend, or a stream in one layer and not in the other |
| `GtPdfiStreamDecodeFailedFinding` | Warning | dump `decodeError`, or malformed data or decode parameters in a filter or predictor of the scan, or a problem a filter decodes around (an unknown PNG row type decoded as None, a single final ASCII85 digit ignored) (§6.5; the description names the filter and the problem) |
| `GtPdfiUnbalancedBlockFinding` | Warning | §5.6 blocks (phase 2; one per source, with the count; each kind balances on its own, so interleaved kinds are no finding; includes a `Q` with no open `q` and a `BT` inside an open `BT`) |
| `GtPdfiContentSyntaxFinding` | Warning | §7.1 |
| `GtPdfiOperatorCrossCheckFinding` | Error | §7.6 |
| `GtPdfiUnresolvedResourceFinding` | Warning | §7.3 (fonts), §5.6 (a `Do` naming a missing XObject) — both phase 2 |
| `GtPdfiUnattributedEventsFinding` | Warning | §7.5 |
| `GtPdfiUnrenderedOperationsFinding` | Warning | §7.5 |
| `GtPdfiSynthesizedAppearanceFinding` | Info | §7.5 |
| `GtPdfiHiddenAnnotationFinding` | Info | raised once per hidden annotation by `GtPdfiDocument` (phase 1); §7.5 uses the same fact but raises nothing more |
| `GtPdfiUnsupportedFeatureFinding` | Info | §6.5 (an unknown filter, a filter after an image filter, an undefined predictor; not image filters), §6.11, §5.6 (form depth), §7.3 |

**Each finding is raised once**: for a given class and subject, only the phase that first detects it raises it; later phases reuse
that fact and raise nothing again (e.g. a missing XObject found while building form invocations in phase 2 is not raised again by
attribution in phase 3).

Every finding answers its subject (a model object the views can open) and a range where one exists. Subjects: scan findings → the
segment, xref entry or section concerned; backend findings → the document (or the page for failed pages); object findings → the
indirect object; content findings → the operation or content source; attribution findings → the source rendering; hidden/synthesized
appearance → the annotation.

