## What changed
The same page is exported twice, on different days and by different producers. The producer and the dates of the Info dictionary, the second element of the trailer `/ID` and the XMP metadata packet differ; nothing else does.

## Why it happens
Different producers exported the page on different days.

## Look at

Noise rules: the rules that hide the identifier, the dates, the producer and the content of the metadata stream. A diff made with fewer rules shows what each one hides.

![GtPdfiShowcaseExamples>>#metadataOnly](images/Showcase-14-Only-metadata-differs-1.png)

Objects: what remains is the length of the metadata stream, which no noise rule covers.

![GtPdfiShowcaseExamples>>#metadataOnly](images/Showcase-14-Only-metadata-differs-2.png)

Without mutool, the object diff is the same: it follows the objects the scan found.

Explained in [Object diff](Object-diff).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '14-metadata-only-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '14-metadata-only-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

