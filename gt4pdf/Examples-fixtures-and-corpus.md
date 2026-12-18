## Examples
gt4pdf is checked with GT examples rather than unit tests. An example builds an object, asserts what must hold for it and answers it, so the same method is both a check and a ready object for the inspector and for these pages. Examples build on each other: the diff of a pair starts from the examples that answer its two documents.

## Fixtures
The fixtures are small hand-made PDFs in `spec/fixtures` of the repository, each stored together with a dump that mutool made of it, so most examples run without mutool. [`GtPdfiFixtures`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiFixtures.class.st) finds them.

**f1**: one empty page whose content stream is empty. [`f1Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L194)

**f2**: a filled and stroked rectangle and the word Hi. [`f2Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L211)

**f3**: f2 after an incremental update that adds a filled square. [`f3Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L338)

**f4**: f2 with every xref offset wrong, which the backend repairs. [`f4Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L371)

**f5**: a form XObject and a widget annotation with an appearance. [`f5Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L422)

**f6**: objects in an object stream, listed by an xref stream. [`f6Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L504)

**f7**: a pair whose two squares are drawn in opposite order. [`f7DocumentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDiffExamples.class.st#L139)

**f8**: a pair whose square changes colour. [`f8DocumentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDiffExamples.class.st#L215)

**f9**: an xref stream with a PNG predictor, a one-element filter array and a stream that does not decode. [`f9Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L575)

**f10**: an inline image and an inline image mask. [`f10Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L102)

**f11**: a pair that changes one operation of almost every type. [`f11ContentDiff`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiOperationTypeExamples.class.st#L169)

**f12**: two ligatures whose /ToUnicode gives one code two characters; MuPDF adds a glyph with gid −1 for the second, which is no unit. [`f12Rendering`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiAttributionExamples.class.st#L43)

**f13**: a linearized file, whose first-page section ends with its own %%EOF and a startxref of 0. [`f13Scan`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiScanExamples.class.st#L87)

**f14**: two link annotations without appearances, which MuPDF does not report; they come from the page's /Annots. [`f14Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L133)

**f15**: text in render modes 0, 1, 2, 3 and 6; MuPDF paints each run of glyphs once for each paint of its mode (fill, stroke, clip), and a colour change or ET ends a run. [`f15Rendering`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiAttributionExamples.class.st#L60)

**f16**: literal strings holding CR LF, CR and LF; MuPDF keeps CR LF as two bytes, so it draws two glyphs for it. [`f16Rendering`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiAttributionExamples.class.st#L96)

**f17**: two annotation dictionaries written directly in /Annots, which have no object number; sources name their annotation by its position in /Annots. [`f17Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L157)

**f18**: an object number missing from the xref; the messages MuPDF prints when the extractor asks for it are not findings. [`f18Document`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiDocumentExamples.class.st#L181)

**f19**: deleted objects written as in-use rows at offset 0, which give one Info finding instead of offset drift. [`f19ZeroOffsetEntries`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiScanExamples.class.st#L135)

**f20**: two /ToUnicode CMaps, one of a simple font and one of a Type0 font; the text of a code is read from them without a backend, falling back to the encoding of the simple font. [`f20Texts`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiTextExamples.class.st#L73)

**f21**: simple fonts without /ToUnicode, whose text comes from WinAnsi, MacRoman, StandardEncoding or /Differences names. [`f21Texts`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiTextExamples.class.st#L124)

**f22**: a pair where a straight apostrophe becomes a typographic one and the next word moves a little; its Text difference is readable without mutool. [`f22DiffWithoutBackend`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiTextExamples.class.st#L168)

## Bytes built in the example
[`GtPdfiFilterExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiFilterExamples.class.st) needs no fixture file: each example encodes its data itself, with small encoders of its own (an LZW encoder among them), and decodes the result again, so every filter, chain and predictor is checked on bytes whose origin is visible in the method.

## Corpus
The corpus in `spec/corpus` holds larger generated documents, one per area of the format, and a few pairs to compare. [`GtPdfiCorpusCheck`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiCorpusCheck.class.st) builds each of them with mutool and compares what gt4pdf finds with facts produced by reference scripts: size, version, page and object counts, scan findings, operators, events, glyphs and attribution, and for the pairs the object and content differences and the change categories. Without mutool the check says that the backend is unavailable. [`GtPdfiCorpusExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiCorpusExamples.class.st) runs the check.

## Views
[`GtPdfiViewsExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiViewsExamples.class.st) opens every view of the documents of all fixtures and of one representative of every other class that has views; one of its examples checks that no such class is left out.

## Showcases
[`GtPdfiShowcaseExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiShowcaseExamples.class.st) answers the pairs of [Showcases](Showcases) and the objects their pages show. Its examples assert nothing.

## Running the examples
An example runs from its method in the coder, alone or together with every example of its class. The corpus and views examples build many documents and open many views, so run them one at a time.

