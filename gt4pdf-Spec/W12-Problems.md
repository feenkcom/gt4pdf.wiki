`GtPdfwProblem` (abstract): `description` (one sentence with the facts, e.g. `No glyph for U+01F600 in SourceSansPro-Regular (3 times)`; a
code point is `U+` and four hex digits, six outside the Basic Multilingual Plane),
`subject` (the value that identifies it) and an origin summary. The document writer keeps one problem per identifying key and counts
repeats: the key is the kind and the subject, for a failed figure also the reason, for a raster fallback also the feature.

| Problem | Subject | Raised when |
|---|---|---|
| `GtPdfwMissingGlyph` | face, character | a character has no glyph and the face's missing-glyph policy records it (§W7.3) |
| `GtPdfwNestingTooDeep` | the depth | graphics states nest deeper than the conformance allows (§W5.11) |
| `GtPdfwDuplicateDestination` | name | a destination is defined twice (§W5.6) |
| `GtPdfwUndefinedDestination` | name | a link or an outline item names a destination never defined (§W5.6) |
| `GtPdfwOverfullBox` | the block summary | a box that never splits does not fit in a frame: a placeholder, a figure with its caption, a table row or a table header (§W8.4) |
| `GtPdfwPageNotExported`, `GtPdfwUnresolvedPageLink` | the link's title and database | §W11.5 |
| `GtPdfwUnresolvedCodeReference` | the class, method or package name | an annotation names a class, method or package that does not exist (§W11.4) |
| `GtPdfwUnsupportedSnippet`, `GtPdfwUnsupportedAnnotation` | the class name / the annotation source | §W11.4 |
| `GtPdfwUnsupportedImageFormat` | the file name | §W11.7 |
| `GtPdfwFigureFailed`, `GtPdfwFigureTimeout`, `GtPdfwFigureRasterFallback` | the snippet uid | §W11.7, §W11.8 |

Errors (`GtPdfwWriterError`, `GtPdfwCommandError`, `GtPdfwUnsupportedFontError`, `GtPdfwUnsupportedImageError`) are for misuse, broken
invariants and input files the writer cannot use; they stop the execution.

