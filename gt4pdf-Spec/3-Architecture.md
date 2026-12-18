```
PDF bytes ──► GtPdfiScanner (Smalltalk) ─────────────► "as written" layer   (GtPdfiScan: revisions, segments, xref, objects with byte ranges)
     │
     └──► backend (GtPdfiMutoolBackend) ─► dump files ─► GtPdfiDumpReader (strict) ─► "as the backend sees it" layer
                                                                                       (GtPdfiDump: objects, pages, events, rasters)
GtPdfiDocument joins both layers (§5.5) and derives:
  document structure (pages, resources, fonts, XObjects, annotations)   ← from the effective object table
  content (tokenized operations, blocks, graphics state)                ← Smalltalk, from decoded stream bytes
  rendering + attribution (events ↔ operations)                          ← §7
  findings                                                               ← §9
GtPdfiDocumentDiff compares two GtPdfiDocuments                          ← §8
```

Packages: `GtPdfi-Model` (everything except the mutool code and the examples, including all `<gtView>` methods),
`GtPdfi-Mutool` (backend, runner, extractor script, mutool locations), `GtPdfi-Examples` (examples, the fixture access class and the
corpus classes). Additional instructions (§0.4) may add a package that depends on these three; the three packages never refer to it. `GtPdfs-Model` and `GtPdfs-Examples` (the specification catalog and its census) depend on the GtPdfi and GtPdfw packages; no GtPdfi package refers to them. `GtPdfs-Model` extends GtPdfi classes with the view *PDF features* of `GtPdfiDocument` and with small methods (`pdfsReaderStatus` on filters and predictors, `pdfsWalk:type:` on values, `addToPdfsUsage:` on operations, `pdfsIsLiveMutool` on backends). The census records through two hooks, one line each: `GtPdfiDocument>>setFile:backend:` hands every read document and its backend to the current value of `GtPdfiCurrentDocumentRecorder`, and `GtPdfwFileWriter>>finishWithRoot:info:` hands every finished file writer to the current value of `GtPdfwCurrentFileRecorder` (§W3.2). Outside a recording both hold null recorders, which do nothing.

Entry points (exact selectors):

```smalltalk
GtPdfiDocument bytes: aByteArray name: aString backend: aBackend
GtPdfiDocument file: aFileReference backend: aBackend
GtPdfiMutoolBackend default                 "mutool from GtPdfiMutoolLocation executable (§4.4), raster scale 2"
GtPdfiMutoolBackend rasterScale: aNumber    "0 = no rasters"
GtPdfiMutoolBackend executable: aFileReference rasterScale: aNumber   "an explicit mutool executable"
GtPdfiNoBackend new                         "scan only"
GtPdfiDumpBackend source: aDumpSource       "an already produced dump (examples use it with the fixture dumps)"
GtPdfiDocumentDiff from: aDocument to: anotherDocument
GtPdfiDocumentDiff from: aDocument to: anotherDocument noiseRules: aCollection   "default: GtPdfiNoiseRule defaultRules"
```

