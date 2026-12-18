## Loading
The `README.md` of the repository gives the Metacello expression that loads the packages.

## mutool
The file-format side needs nothing else: without mutool, the byte scan, the object tables, the page tree, the operations of every content stream with their graphics state, and the object and content diffs all work. MuPDF's `mutool` adds what only a renderer knows: the drawing events of each page and its raster, and with them the attribution of marks to operators, point queries and the pixel diff.

[`executable`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Mutool/GtPdfiMutoolLocation.class.st#L12) looks for it. On Windows it is expected in the folder that GT distributions provide, `FileLocator imageDirectory / 'libraries-extra' / 'mutool-1.24.2'`; on other systems as the `mutool` command on the `PATH`. When mutool is not found, a document is built from the scan alone and carries a finding that says so.

## Entry points
- A document is made with `GtPdfiDocument file: aFileReference backend: aBackend`, or from bytes with `GtPdfiDocument bytes: aByteArray name: aString backend: aBackend`.
- `GtPdfiMutoolBackend default` runs the mutool that the lookup finds and renders rasters; `GtPdfiMutoolBackend rasterScale: aNumber` chooses their scale (`rasterScale: 0` renders none), and `GtPdfiMutoolBackend executable: aFileReference rasterScale: aNumber` uses an explicit executable.
- `GtPdfiNoBackend new` scans only, and `GtPdfiDumpBackend source: aDumpSource` reads a dump made before.
- Two documents are compared with `GtPdfiDocumentDiff from: aDocument to: anotherDocument`, or with `GtPdfiDocumentDiff from: aDocument to: anotherDocument noiseRules: aCollection` to choose the noise rules.

## A first document
This snippet scans one of the showcase files without a backend; inspect its result to start exploring.

```smalltalk
GtPdfiDocument
	file: GtPdfiFixtures specDirectory parent / 'showcases' / '04-typo-fix-a.pdf'
	backend: GtPdfiNoBackend new
```

