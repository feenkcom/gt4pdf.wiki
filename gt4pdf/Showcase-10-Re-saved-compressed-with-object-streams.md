## What changed
The same notice is saved by another tool. A has an uncompressed content stream and a classic xref table. B compresses its content, keeps its dictionaries in an object stream and lists them in an xref stream.

## Why it happens
A different tool saved the same page.

## Look at

Objects: B's trailer is its xref stream's dictionary, so the entries of that stream appear as added; the content itself compares equal.

![GtPdfiShowcaseExamples>>#resavedCompressed](images/Showcase-10-Re-saved-compressed-with-object-streams-1.png)

Anatomy of A: objects, an xref table and a trailer.

![GtPdfiShowcaseExamples>>#resavedCompressedDocumentA](images/Showcase-10-Re-saved-compressed-with-object-streams-2.png)

Anatomy of B: an object stream and an xref stream instead.

![GtPdfiShowcaseExamples>>#resavedCompressedDocumentB](images/Showcase-10-Re-saved-compressed-with-object-streams-3.png)

Without mutool, the object diff and both anatomies are the same, since they come from the scan.

Explained in [The file as written: byte scan](The-file-as-written-byte-scan).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '10-resaved-compressed-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '10-resaved-compressed-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

