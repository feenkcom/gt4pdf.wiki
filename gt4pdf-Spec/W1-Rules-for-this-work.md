All rules of §C1 apply. Part B adds:

- **Prefix and packages**: the class prefix is `GtPdfw`; the packages are those of §W3.2. `GtPdfw-Model`, `GtPdfw-Bloc` and
  `GtPdfw-Lepiter` never refer to GtPdfi classes; only `GtPdfw-Tools` and `GtPdfw-Examples` do.
- **Determinism**: for the same commands and the same image and font data, the writer writes the same bytes, in any image of the same
  GT version and on any platform. Nothing in the output depends on the time, random numbers, identity hashes, dictionary iteration
  order or the default string comparison; every collection whose order reaches the output has an explicit order in this document. The
  Flate bytes are those of the write mode's deflater, by default `ZLibWriteStream` (pure Smalltalk), a stated dependency. Figures captured from Bloc (§W11.7) are inputs:
  their pixels depend on the platform's rasterizer and on what the examples answer, so Lepiter exports repeat byte for byte only with a
  filled figure cache.
- **Numbers in values and operands** are written only by `GtPdfwInteger` and `GtPdfwReal` (§W4.2). Never write `printString` of a
  `Float` or `Fraction` into a PDF.
- **No silent loss**: whenever the writer cannot do exactly what was asked (a character without a glyph, a link to a page not exported,
  a figure that failed, a figure drawn as raster instead of vector), it does the documented fallback and records a problem (§W12). A
  problem never stops a document; misuse and broken invariants are errors and stop it.
- **Streaming**: objects are written to the output as soon as they are complete (§W4.5). Long-lived structures keep only what §W10.6
  lists. A long-lived object (a problem, a font code, a destination) never refers to a block, a command, a chapter or a figure: it keeps
  a `GtPdfwOriginSummary` (§W6.7) instead.
- **Commands are values**: a command never changes after it is created, refers only to immutable values (numbers, points, rectangles,
  colours, strings, paths, glyph runs, images, forms, link targets, deferred contents, and its origin), never to a `GtPdfwArray` or
  `GtPdfwDictionary`, and executing it on two fresh writers writes the same bytes. Builders (§W6.5, §W8.2) hold the current state; commands carry absolute state.
- **Variants are classes**: write modes, recording policies, halt policies, link targets, list kinds, page-label styles, figure policies,
  public-URL policies, problem kinds, deflaters, missing-glyph policies, width rules, character coverages, document `/ID` rules
  and conformances are class hierarchies, never symbols.
- **Extension methods**: only `GtPdfw-Tools` (protocol `*GtPdfw-Tools`) extends classes of another package, and only those of
  `GtPdfw-Model`, with: `<gtView>` and `<gtAction>` methods that need GtPdfi or mutool, and `GtPdfwExecution>>inspection`. No other
  extension methods, in any GtPdfw package.
- **External processes**: only `GtPdfw-Tools` and the examples run mutool, through `GtPdfiMutoolBackend` and its locations. Everything
  works without mutool (§C2).

**Intended exceptions** to §C1:
- `GtPdfwTrueTypeFile` reads big-endian integers from a `ByteArray` (`unsignedShortAt:bigEndian:` and its own helpers); glyph data
  (`glyf`) stays as byte intervals of the file.
- `GtPdfwFonts` (class side) reads a face on first use and keeps it (the one allowed lazy cache); `resetCache` drops it. The figure
  cache (§W11.7) is a directory, not an accessor.
- In `GtPdfw-Lepiter`, Lepiter objects are foreign: it dispatches with Lepiter's visitors (`acceptVisitor:`), reads
  `LeHtmlTextLine>>kind` and code-block language tokens (Lepiter data, §W11.4), and tests `isKindOf: GtPresenterSlideShowElement` once,
  to recognise a slideshow (§W11.4). Lepiter and Bloc answer `nil` for absent things (`referencedExample`, `snippetElement exception`,
  `language`, `caption`): `GtPdfw-Lepiter` tests them with `isNil` where it receives them and turns them into GtPdfw null objects at once.
  The preview selectors and label selectors of Lepiter data are passed to Phlow (`GtPhlowView>>on:perform:`) and Lepiter (`labelFor:`)
  as they are; GtPdfw sends no `perform:` itself. Nowhere else.
- In `GtPdfw-Bloc`, Sparta objects are foreign: the recording canvas (§W11.8) answers whatever Sparta asks and records only what §W11.8
  lists.
- The memory measurement of §W15.9 uses `Smalltalk vm` statistics and `Smalltalk garbageCollect`.

