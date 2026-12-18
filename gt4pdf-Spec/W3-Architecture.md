### W3.1 Layers

```
Lepiter page / database ──► GtPdfwLepiterExport (GtPdfw-Lepiter) ──► chapters of blocks, built on demand (GtPdfwChapterSource)
                                                                        │
Flow level:    GtPdfwFlowBuilder ──► blocks ──► GtPdfwLayout ───────────┤ laid-out pages (boxes that know their blocks)
                                                                        ▼
Drawing level: GtPdfwPageBuilder ──────────────────────────► commands (GtPdfwCommand), from a GtPdfwCommandSource
                                                                        │
                                   GtPdfwExecution runs them one at a time on a target, with a recording policy:
                                      GtPdfwPdfTarget ─► GtPdfwDocumentWriter ─► GtPdfwFileWriter ─► bytes
                                      GtPdfwPreviewTarget ─► GtPdfwPagePreview (drawn by a Bloc element)
                                      records ─► GtPdfwPageRecord / GtPdfwCommandRecord (provenance)
Bloc elements ──► GtPdfwElementFigureBuilder (GtPdfw-Bloc) ──► a raster image, or a form of commands (vector)
```

1. **Objects** (§W4): PDF values, indirect objects, streams, and the streaming file writer that numbers them and writes xref and trailer.
2. **Document** (§W5): the domain objects of a PDF — pages, fonts, images, forms, graphics states, link annotations, destinations,
   outline, page labels, information — each of which knows the objects it writes. `GtPdfwDocumentWriter` owns them while a document is
   written.
3. **Commands** (§W6): immutable steps with absolute state, executed on a target; the PDF target turns them into operators and objects.
4. **Fonts** (§W7): TrueType files, faces, glyph runs, codes and subsets.
5. **Layout** (§W8): blocks laid out into pages, producing commands.
6. **Tools** (§W10): preview, player, PDF of the current page, debugger, link to the inspector.
7. **Lepiter export** (§W11): Lepiter pages and databases as chapters of blocks, with figures from Bloc elements.

Both models the user asked to compare are present, at different levels: the **domain objects** of §W5 are the nouns of a PDF (what it
consists of); the **commands** of §W6 are the verbs (the steps that build it). Commands are what you see before and while writing; domain
objects are what you explore while and after writing. A text command refers to a font face; the font resource keeps which codes the
commands used.

### W3.2 Packages

| Package | Contains | May use |
|---|---|---|
| `GtPdfw-Model` | layers 1–5, executions and recording, the preview, the command player, the debugger halt (`GtPdfwCommandHalt`) with its debugger views and actions (§W10.5), all their views | Pharo, GT (Bloc, Brick, Phlow, Sparta-Core API, the GT debugger) |
| `GtPdfw-Bloc` | element figures: raster capture (W7) and the recording Sparta canvas (W8) | GtPdfw-Model, Bloc, Sparta, Skia |
| `GtPdfw-Lepiter` | layer 7 | GtPdfw-Model, GtPdfw-Bloc, Lepiter (`Lepiter-Core`, `Lepiter-Export`, `Lepiter-HTML` for `LeHtmlTextLine`), GT coder (`GtPharoStyler`, `GtPharoSnippetCoder`, `GtPharoMethodCoder`), GT (Bloc, Brick, Phlow, Presenter) |
| `GtPdfw-Tools` | the inspector link, the views and actions that run GtPdfi or mutool | GtPdfw-Model, GtPdfi-Model, GtPdfi-Mutool |
| `GtPdfw-Examples` | all examples, the oracle (§W14.2), the Lepiter fixtures (§W14.4) | all of the above |
| `GtPdfs-Model` | the specification catalog, the support derived from the code, the census and their views | GtPdfi-Model, GtPdfi-Mutool, GtPdfw-Model |
| `GtPdfs-Examples` | the examples and checks of the catalog and the census, and the export of the spec instructions (`GtPdfsInstructionsExport`) | all of the above, GT (`GtLLepiterContentExporter` of Gt4LlmCore, Iceberg) |

`BaselineOfGt4PDF` loads them after the GtPdfi packages, in the order of the table; each phase adds the packages it creates (§W0.3). The GtPdfs packages are loaded last and belong to no phase. GtPdfw-Model has one hook for them, the current value of `GtPdfwCurrentFileRecorder`, a dynamic variable whose default, `GtPdfwNoFileRecorder`, does nothing: `GtPdfwFileWriter>>finishWithRoot:info:` hands it every finished file writer, and the oracle of GtPdfw-Examples reports to it each check it performs, with the bytes it checked (`recordCheck:ofBytes:`).
Nothing in GtPdfi refers to GtPdfw.

### W3.3 Entry points (exact selectors)

```pharo
"Drawing level"
script := GtPdfwScript new.
script page: GtPdfwPageSize a4 do: [:page | page ... ].   "page is a GtPdfwPageBuilder (§W6.5)"
script commands.                                          "the commands, before anything is written"
script pdfBytes.                                          "readable mode, no recording; a ByteArray"
script pdfBytesIn: aWriteMode.                            "GtPdfwReadableMode new or GtPdfwCompactMode new"
script execution.                                         "a finished GtPdfwExecution, readable mode, GtPdfwRecordAll (examples use it)"
script writeTo: aFileReference.                           "compact mode, no recording"
script writeTo: aFileReference mode: aWriteMode.          "with the options of the mode (§W4.4)"
GtPdfwPageSource                                          "abstract: pages produced on demand for long drawing-level documents (§W6.5)"
GtPdfwDocument                                            "abstract: what a script and a flow document share (§W6.6)"

"Flow level"
document := GtPdfwFlowDocument new.
document title: 'A small book'.
document chapter: 'Getting started' do: [:flow | flow ... ].   "flow is a GtPdfwFlowBuilder (§W8.2); evaluated at once"
document chapterSource: aChapterSource.                    "chapters built on demand (§W8.6)"
document commandSource.                                    "a new GtPdfwLayoutCommandSource: lays out lazily"
document pdfBytes. document execution. document writeTo: aFileReference. document writeTo: aFileReference mode: aWriteMode.
document chapterAt: 3.                                     "a flow document with chapter 3 alone (§W10.7)"

"Executing, stepping, inspecting (§W6.6, §W10)"
execution := GtPdfwExecution source: aCommandSource target: aTarget recording: aRecordingPolicy.
execution step. execution run. execution runToEndOfPage. execution runTo: anIndex.
GtPdfwPlayer on: script.  GtPdfwPlayer on: (document chapterAt: 3).
execution debug.                                           "opens the GT debugger on a new process (§W10.5)"
execution inspection.                                      "GtPdfw-Tools: the written bytes in GtPdfi, mapped to commands (§W10.4)"

"Lepiter (§W11)"
export := GtPdfwLepiterExport page: aLePage.
export := GtPdfwLepiterExport pages: aCollectionOfLePages title: aString.
export := GtPdfwLepiterExport database: aLeDatabase.
export flowDocument.                                       "the flow document, before anything is built"
export exportToBytes.                                      "a GtPdfwLepiterExportResult with its bytes"
export exportTo: aFileReference.                           "a GtPdfwLepiterExportResult with its file"

"Any GT element as a figure (§W11.7)"
GtPdfwElementFigureBuilder element: anElement width: aNumber policy: aFigurePolicy
                                                           "answers a GtPdfwFigureResult: a GtPdfwFigure (image or form,
                                                            natural size, problems) or a GtPdfwFailedFigure"
```

