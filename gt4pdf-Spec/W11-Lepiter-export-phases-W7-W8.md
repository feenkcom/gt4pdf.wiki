### W11.1 Entry points and settings
`GtPdfwLepiterExport` (package `GtPdfw-Lepiter`): `page: aLePage` (one chapter), `pages: aCollection title: aString` (one chapter per
page, in the given order, the title is the document's), `database: aLeDatabase` (§W11.2). Settings, each with its default:
- `style:` and `template:` (§W8);
- `mode:` — `GtPdfwCompactMode new` (§W4.4); a mode with options writes the export with them, e.g. as PDF/A-2b (§W5.11);
- `figures:` — `GtPdfwVectorFigures new` (phase W7 used `GtPdfwRasterFigures new`, which stays available), or `GtPdfwNoFigures new`
  (placeholders `Figure not exported`); examples always set it explicitly;
- `figureCache:` — `GtPdfwNoFigureCache new` or `GtPdfwFigureCache directory: aFileReference`;
- `publicBaseUrl:` — a URL string, or an empty string for none (the default, §W11.5); `publicUrl:` takes the policy itself, a
  `GtPdfwPublicUrl` or `GtPdfwNoPublicUrl new`;
- `codeAppendix:` — true for `page:` and `pages:title:`, false for `database:`; the appendix is written only when an annotation of the export names code that exists: `wantsCodeAppendix` answers the setting, `hasCodeAppendix` whether the export has the appendix (§W11.6), as `GtPdfwFlowDocument` has `tableOfContents:` and `hasTableOfContents`;
- `skippedExamples:` — `'Class>>selector'` strings never executed (their figures and labels are placeholders);
- `skippedSnippets:` — snippet uid strings whose figures are the placeholder `Figure skipped`;
- `figureLog:` — `GtPdfwNoFigureLog new`, or `GtPdfwFigureLog file: aFileReference`, which appends a line with the snippet uid (and the
  example, if any) before each figure is built and before each labelled example runs;
- `measuringMemory:` — false (§W11.9);
- `recording:` — `GtPdfwNoRecording new`.
With `GtPdfwNoFigures`, labelled `{{gtExample:}}` annotations are not run either: they show the raw label.
`flowDocument` answers the `GtPdfwFlowDocument`, with a table of contents only when the export has more than one page (the code appendix does not count, §W11.6); `exportToBytes` and `exportTo:` answer a `GtPdfwLepiterExportResult` (§W11.9).

### W11.2 Chapters and their order
`GtPdfwLepiterChapterSource` holds the ordered pages and builds a chapter only when asked (§W8.6):
- `page:` and `pages:title:`: the given pages, level 1.
- `database:`: when `tableOfContentsNodes` is not empty, walk it depth first, skipping every `LeTableOfContentsRestNode` and its
  children; each node's page becomes a chapter whose level is the node's depth (1 for a root); then every page of the database not
  reached, sorted by title by code point, at level 1. Without a table of contents: all pages sorted by title, level 1. A page appears
  once (its first occurrence).
- A chapter's title is the page title; its destination name is `page-` followed by `aPage uid asString`.

### W11.3 Origins
Every block made from a snippet has a `GtPdfwLepiterSnippetOrigin` (snippet, page) as its origin; its summary holds the snippet uid,
page uid and page title, and its views spawn the snippet and the page. A command made from the block has a `GtPdfwBlockOrigin`, which
asks the snippet origin for its description (page title and snippet uid, then the block's line), its summary and the snippet and page
entries of its chain. So from any command of a player or of a recorded page the chain command → block → snippet → page is one click each.

### W11.4 Mapping (exact)
**Snippets** are visited with Lepiter's visitor (`aSnippet acceptVisitor:`). The export's visitor implements every visitor method of the
table itself and never calls the inherited ones (they visit children and links); it visits children itself, as said below the table. The
visitor methods decide:

| Visitor method (snippet) | Blocks |
|---|---|
| `visitTextSnippet:` (`LeTextSnippet`, and `LeCommentSnippet`, which dispatches there) | the text's blocks, below |
| `visitBlockQuoteSnippet:` | a quote of the text's blocks |
| `visitPharoSnippet:` | a highlighted code block (§W11.6) |
| `visitPharoLinkSnippet:`, `visitGemStoneSnippet:`, `visitPythonSnippet:`, `visitJavaScriptSnippet:`, `visitTextualSnippet:` (shell scripts and other textual snippets) | a plain code block of its `contentAsString` |
| `visitUnknownSnippet:` | a placeholder `Not exported: unknown snippet`, problem `GtPdfwUnsupportedSnippet` |
| `visitExampleSnippet:` | a code block of the example method's source, highlighted as a method, when `noCode` is false and `codeExpanded` is true; independently, a figure of the preview (§W11.7) when `previewExpanded` or `noCode` is true; code first |
| `visitElementSnippet:` | a plain code block of its code when `codeVisible`; then a figure of its element; a slideshow (its display element `isKindOf: GtPresenterSlideShowElement`) gives one figure per slide of `displayElement slideShowViewModel slideShow slides slides`, each from `aSlide asElement`, height `elementHeight`, captioned `Slide k of n` (a slideshow without slides: one figure of its element) |
| `visitPictureSnippet:` | a figure of the picture (§W11.7), captioned with `caption` when it has one; a missing file: placeholder `Figure failed: file not found` and `GtPdfwFigureFailed` |
| `visitWardleyMapSnippet:` | a figure of its element |
| `visitYoutubeReferenceSnippet:` | a placeholder `Video:` and a link run to its URL |
| `visitChangesSnippet:` | a placeholder `Changes: <file name>` |
| any other (`visitSnippet:`) | a placeholder `Not exported: <snippet class name>`, problem `GtPdfwUnsupportedSnippet` |

Visitor methods not in the table are inherited from `TLeModelVisitor` (the export's visitor uses that trait) and end in a row of the
table (e.g. `visitPharoRewriteSnippet:`, `visitGQLSnippet:`, `visitWordSnippet:` → `visitSnippet:`, a placeholder;
`visitSlideshowSnippet:` → `visitTextualSnippet:`, a code block). Its abstract superclass `GtPdfwLepiterModelVisitor`, which the code-reference scan (§W11.6) shares, implements `visitGitHubSnippet:`,
`visitGitHubIssueSnippet:` and `visitGitHubTagSnippet:`, which the trait lacks, as the last row. Children of a snippet follow it inside `GtPdfwIndentBlock`s, one level
per depth, at most 5 (deeper ones stay at 5).

**Text into blocks.** Read the AST (`aLeTextSnippet ast`, `LeContentNode` subclasses), never the styled text; Lepiter parses a block quote (and a new text snippet) only in a database, so a snippet without AST is parsed with `LeParser parseWithErrors:`, as Lepiter parses it. Split its parts into lines
at end-of-line text nodes, as `LeHtmlTextSnippetVisitor>>textLinesIn:` does. A `LeHeaderNode`, `LeCodeBlockNode` or `LeTableNode` is a block
of its own and ends the current block. Classify each other line with `LeHtmlTextLine class>>nodes:eol:` (its `kind`: quote `>`, bullet
`- `, numbered `N. `, else plain). Consecutive lines of one kind form one block: plain lines one paragraph, their lines separated by line
ends (§W8.3); bullet and numbered lines one list (a numbered list starts at the number of its first line); quote lines one quote. An empty
line ends the paragraph. No nested lists.

| Node | Runs or blocks |
|---|---|
| `LeTextNode` | text run (body) |
| `LeBoldNode`, `LeItalicNode` (nested: bold italic) | bold / italic run |
| `LeInlineCodeNode` | inline code run |
| `LeHeaderNode` (`headerLevel` n) | heading of level n + 1 (at most 6) |
| `LeCodeBlockNode` | code block. Language: the `language` token's value without a leading `language=`, in lower case; absent → plain. `pharo`, `smalltalk`, `st` → highlighted as a snippet; `smalltalk-method` → highlighted as a method; others plain. The code is the `code` token's value without its first and last line end |
| `LeExternalLabelUrlLinkNode` | link run (URI) with the label |
| `LeExternalUrlLinkNode` | link run (URI) with the URL as text |
| `LeExternalImageLinkNode` | a figure of the image (§W11.7) after the block |
| `LeDoubleBracketLinkNode` (`linkUID` is the title), `LePageAnnotationNode` (`pageName`, `dbUuidString`, label) | page link (§W11.5) |
| `LeTableNode` | table; `header` is the header row when present |
| `LeClassAnnotationNode` | inline code run: the label (below), else the class name; a code-appendix link when the appendix is on; with `expanded`, a highlighted code block of `definitionString` after the block |
| `LeMethodAnnotationNode` | inline code run: the label, else `Class>>selector`; appendix link; with `expanded`, a highlighted method code block of its source after the block |
| `LeExampleAnnotationNode` | with a label: the example's value (below) as a text run; with `previewExpanded`: a figure of its preview after the block; otherwise an inline code run `Class>>selector` with an appendix link |
| `LePackageAnnotationNode`, `LePragmaAnnotationNode` | inline code run: the label, else the name (a package that does not exist: below) |
| `LeSymbolAnnotationNode` | inline code run: the name |
| `LeTodoAnnotationNode` | italic text run: its label, else its source |
| any other annotation (also a `SmaCCErrorNode`) | inline code run of its source, problem `GtPdfwUnsupportedAnnotation` |

**Labels.** A label argument starting with `#` names a selector: the label is `labelNode labelFor: anObject` (the referenced class, or
`CompiledMethod`), as GT shows it. For an example annotation with a label, the example is run (unless skipped) and the label is
`labelFor:` of its return value; when it fails or is skipped, the raw label with the problem `GtPdfwFigureFailed` or none for skipped.
A class, method or package that does not exist gives its inline code run with the raw label (else the name) and without appendix link,
and the problem `GtPdfwUnresolvedCodeReference`; an expanded one then has no code block.

### W11.5 Links
A page link is resolved by title (`linkUID`, `pageName`) in the database named by `db=` when given and loaded, otherwise in the database of
the snippet's page.
- A page of the export: a link run to its chapter's destination (`page-<uid>`).
- A page that exists but is not exported: with a public base URL and a page of the database of an exported page, a link run to `&lt;base URL&gt;&lt;file
  name>`, the file name being the one `LeExportPageLinksBuilder` gives the page when built with that database (`index` for its main page,
  otherwise the title made file-safe, `-` and the uid in base 36), followed by the text ` ↗` (U+2197) in monoRegular; otherwise the label in
  the style's `unresolvedLinkColor` (gray 0.4) and the problem `GtPdfwPageNotExported`.
- A link that resolves to no page (a missing page, or `db=` naming a database not loaded): the label in `unresolvedLinkColor`, problem
  `GtPdfwUnresolvedPageLink`.

### W11.6 Code
**Highlighting.** Pharo code is styled headless with `GtPharoStyler new coderViewModel: (GtPharoSnippetCoder forSource: aString)
asCoderViewModel; style: aString asRopedText`, method sources with `GtPharoMethodCoder forMethod: aCompiledMethod` the same way; the styled
text is read span by span (`aText iterator`, `nextSpan`). Kept: the foreground colour (`aBlThemeableColor blocResolveColorForTheme:
BrGlamorousLightTheme new`, so the user's theme does not matter), weight (≥ 600 → bold) and emphasis (italic); faces monoRegular, monoBold,
monoItalic, monoBoldItalic. Everything else is ignored. A styler error gives a plain code block (no problem).

**Code appendix** (`codeAppendix: true`). When an annotation of the export names a class or method that exists (`GtPdfwLepiterCodeReferenceScan` visits the text and block-quote snippets of the pages before anything is built; it and the annotation visitor ask one `GtPdfwLepiterAppendixLinkRule` which annotation links to the appendix, so the appendix exists exactly when a run links to it), a last chapter "Code references" (level 1, destination `code-references`) with one entry per
distinct class or method that an annotation of the export names and that exists, in the order first referenced: an anchor
(destination `code/<Class>>selector>` or `code/<Class>`), a heading of level 2 (`Class>>selector` or the class name, with the usual
heading destination, §W8.7) and a highlighted code block (the method source; for a class its `definitionString` then its comment as a
paragraph). The annotation's run links to its entry's anchor.

**What is left out.** An export has a table of contents only when it has more than one page, and a code appendix only when the appendix has an entry; the export of a single page without code references is one chapter, with neither.

### W11.7 Figures
A figure is built when its chapter is built (§W8.6) and dropped with it. `GtPdfwElementFigureBuilder element: anElement width: aNumber policy:
aFigurePolicy` (package `GtPdfw-Bloc`) settles and draws the element and answers a `GtPdfwFigureResult`: a `GtPdfwFigure` (an image or
a form, its natural size, its problems) or a `GtPdfwFailedFigure`; the Lepiter export uses it for every element. Its natural size is the element's bounds after settling (as `BlExporter>>computeBounds`,
effects included) in logical pixels, × (frame width / 600) points; then §W8.4 scales it to the available width.
- **Elements**: an element snippet's display element (`(LeExportUtility newSnippetElementFor: aSnippet) snippetElement displayElement`,
  removed from its parent; when `snippetElement exception` is not nil, the figure failed); an example preview by running the example
  (`aSnippet referencedExample compiledMethod gtExample asExampleWithResult returnValue`) and building `GtPhlowView empty on: result perform:
  previewShowSelector` (default `#gtViewsFor:`) with `asElementDo:`, as `LeExampleToPngExporter` does (a preview selector with two
  arguments fails); annotation previews the same way with the annotation's settings. Width 600 logical pixels; height `elementHeight` /
  `previewHeight` (default 300).
- **Settling**: in a `BlScripter` (`maxPulseElapsedTime: 60 seconds`; space extent width × height; `set element:`; `play`); a
  `BlDevScripterPulseTimeoutError` is the problem `GtPdfwFigureTimeout`, and the figure is used as it is.
- **Raster** (`GtPdfwRasterFigures`, package `GtPdfw-Bloc`, phase W7): `Bloc preferableSpartaCanvas extent: (bounds extent * 2) ceiling`,
  filled white, the element drawn with `fullDrawOnSpartaCanvas:` under a scale of 2 and a translation by the bounds' origin, `snapshot`,
  `SkiaImage>>data asByteArray` in the colour type its `imageInfo` gives, converted to RGB samples, into `GtPdfwRasterImage rgb:width:height:
  identity:` (opaque, no soft mask; identity = the cache key).
- **Pictures**: the attachment through `aSnippet urlStringUtility` (`isFile`, `asFileReference`, as `LeExportPictureResourceBuilder` does):
  PNG and JPEG become images (natural size: pixels × 0.75 points); other formats the problem `GtPdfwUnsupportedImageFormat` and a
  placeholder; a URL that is not a file a placeholder with the URL as a link (the exporter downloads nothing).
- **Failures**: an error while building, settling or drawing gives a `GtPdfwFailedFigure`, written as the placeholder
  `Figure failed: <description>`, with `GtPdfwFigureFailed`; `GtPdfwNoFigures` asked for a figure directly answers a failed figure with
  the reason `figures are not exported` (in an export it gives `Figure not exported` without building anything); a skipped example gives
  `Figure skipped` without running anything.
- **Cache** (`GtPdfwFigureCache directory:`): a finished figure (raster: width, height, samples; vector: the form's commands without
  their origins, faces by family, weight and style, written with STON — only the shared faces of `GtPdfwFonts`, since reading answers the shared face;
  storing another face raises `GtPdfwWriterError`; on reading, the commands get the figure's origin) and its problems
  (with their summaries) are stored under the MD5 of: the snippet uid; for an annotation preview its
  source and position; the code (the snippet's code, or the example method's source); the settings; the figure policy class name; the scale.
  A cached figure brings back its problems. Failed and timed-out figures are not cached.

### W11.8 Vector figures (phase W8, package `GtPdfw-Bloc`)
`GtPdfwSpartaCanvas`, a subclass of the abstract `SpartaCanvas`, whose painters, clipper, transformation builder, layer builder, path
builder, shape factory and paint provider subclass the abstract Sparta-Core classes, records an element's drawing into a `GtPdfwForm`:
- the element is drawn in logical pixels, y down; the form's transform flips and scales it to points (frame width / 600);
- Sparta's transformation pushes and clip pushes become nested groups (a clip push opens a group with its clip; a transformation push a
  group with its matrix; pops close them in order);
- solid fills and strokes (rectangles, rounded rectangles, circles, ellipses, lines and paths; arcs converted to cubic curves) become fill
  and stroke commands with their colour and alpha; Forms and Skia images become raster images;
- text runs (`SkiaTextRun`: `glyphs`, a `ByteArray` of 16-bit little-endian glyph ids; `font typeface familyName`, `fontStyle weight`,
  `isItalic`, `font size`) become text commands with `GtPdfwGlyphRun glyphs:face:size:` (texts from the face's cmap, §W7.2) at the run's
  baseline. The face: among the GT faces of the run's family and style, the one whose glyph-run width for the run's glyphs at the run's
  size equals the run's `advance` within 0.01 point, the nearest weight to the reported one when several do (Skia may report a weight
  other than the file's); when none does, the figure falls back to raster;
- anything else — a text run whose family is not a GT font, a text run with glyph 0 (a character the font has no glyph for: the figure could only show
  `.notdef`, without a character to report), an editor paragraph (`SkiaParagraph>>paintOn:at:` asks for the native
  `surfaceCanvas`), a box shadow, a gradient, a filter, a translucent layer, a non-solid paint, an SVG element — makes the whole figure a
  raster figure instead, with the problem `GtPdfwFigureRasterFallback` naming the first such feature.
Milestone W8.1 re-probes the Sparta protocol GT sends (start from `spec/writer/SPARTA-PROBE.md`; probe with a logging canvas, not with
method wrappers on Sparta classes). Elements in examples set `fontName: 'Source Sans Pro'` (the default family is a system font).

### W11.9 The export result
`GtPdfwLepiterExportResult`: the bytes or the file, the execution (its `records` when recording), pages written, size, chapters (Lepiter
page → level, first and last PDF page), figures (per kind: count, raster, vector, failed, skipped, cached, and the time spent), links
(internal, public, appendix, unresolved), problems, total time, the retained state at the end (§W10.6), and the memory statistics of §W15.9
when asked for (`measuringMemory: true`).

