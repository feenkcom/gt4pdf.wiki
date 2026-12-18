## Why a backend
The scan knows what is written, but not what a renderer makes of it: which glyph a code selects, where each mark lands, what the page looks like. A real renderer answers that. gt4pdf asks MuPDF's `mutool` for these facts and only for facts; everything is interpreted in Smalltalk.

## The dump
The backend writes a dump: a manifest, the object table as the renderer sees it, one file per page with its content sources and their drawing events, the raw and decoded bytes of every stream, and optional rasters. Geometry is in device space, one unit per point, with the origin at the top left of the page. The dump of fixture f2 has one page with a single content source.

![GtPdfiDumpReaderExamples>>#f2Dump](images/The-backend-dumps-and-mutool-1.png)

## A strict contract
[`GtPdfiDumpReader`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDumpReader.class.st) checks each file of a dump against the JSON schema of the format, field by field, plus the rules that link the files, and stops at the first problem with the path of the offending value. A rejected dump never becomes half a document: the document is built from the scan alone, with a finding that carries the message. A page that reports an operator outside the vocabulary, for instance, is rejected at pages/0001.json.sources\[0\].operatorNames\[12\].

## The runner
[`GtPdfiMutoolRunner`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Mutool/GtPdfiMutoolRunner.class.st) writes the PDF and the extractor script into a fresh temporary folder, runs mutool once for the whole document and reads the result. If that run fails, it extracts the document alone and then every page separately, so that a crashing page costs only that page. Each invocation and every line mutool printed are kept in a run record, and the printed lines become findings.

## Three backends
- [`GtPdfiMutoolBackend`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Mutool/GtPdfiMutoolBackend.class.st) runs mutool.
- [`GtPdfiDumpBackend`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiDumpBackend.class.st) reads a dump made before; most examples use it with the dumps stored beside the fixtures.
- [`GtPdfiNoBackend`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiNoBackend.class.st) adds nothing: the document comes from the scan alone.

Next: [Document structure](Document-structure).

