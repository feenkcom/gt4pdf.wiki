### 7.1 Tokenizer (phase 2)
- Input: decoded bytes of a content source. Page contents with several streams: concatenate the decoded streams with one LF
  between them; every operation range maps back to its stream object and offset (an operation spanning two streams belongs to
  the first and raises no finding: PDF 32000-1 §7.8.2 lets a page split its contents at any token boundary).
- An operation's range runs from the start of its first operand (or of the operator when it has none) to the end of the operator
  token; for `BI` to the end of `EI`. Bytes that cannot be parsed (an unterminated string, a stray `)`) give one
  `GtPdfiContentSyntaxFinding` (subject: the content source) and are skipped up to the position where parsing failed (at least one
  byte); pending operands are kept (D-018).
- Tokens as in §6.3 plus operators: any other regular-character sequence. Operands accumulate until an operator. `true`, `false`
  and `null` are operands; content streams have no references, so `R` is an operator token (an unknown operator).
- Inline images: `BI` &lt;dictionary entries&gt; `ID` &lt;one whitespace byte&gt; &lt;binary data&gt; &lt;whitespace&gt; `EI`, where `EI` must be preceded by
  whitespace and followed by whitespace or the end of the data. The whole `BI…EI` is one operation `BI` whose operands are the
  dictionary entries in order (keys as names, values as values) followed by the binary data as a `GtPdfiString`. Fixture f10 has an
  inline image and an inline image mask; corpus `c05-images.pdf` has inline images whose values are arrays (`/D [1 0]`,
  `/F [/A85 /Fl]`), an array holding `null` and a dictionary (`/DP`), and an array holding a hex string (`/CS [/I /RGB 1 <…>]`).
- Operands left over at the end of a source → `GtPdfiContentSyntaxFinding`.
- Resources: page contents use the page's (inherited) `/Resources`; a form uses its own `/Resources`, or the invoker's if absent;
  an appearance uses its own `/Resources` or none.

### 7.2 Operator families (phase 2)
One class per family; operators of a family share the family's parameters. **Where operators differ in behaviour (their effect on the
graphics state, e.g. `q`, `Q` and `cm`), that difference is expressed by polymorphism** — a subclass of the family per operator with a
different effect (e.g. `GtPdfiSaveOperator`, `GtPdfiRestoreOperator`, `GtPdfiConcatenateMatrixOperator` under the special graphics
state family), or an effect strategy object per operator. Never store a selector to `perform:` or a block as an operator's behaviour. The vocabulary is the schema's
`operatorName` enum plus `SC`, `sc`, `gs` and `BI` (operators MuPDF never reports). Families: general graphics state (`w J j M d ri i gs`), special graphics state (`q Q cm`),
path construction (`m l c v y h re`), path painting (`S s f F f* B B* b b* n`; parameters: fills, strokes, even-odd, closes),
clipping (`W W*`), text object (`BT ET`), text state (`Tc Tw Tz TL Tf Tr Ts`), text positioning (`Td TD Tm T*`),
text showing (`Tj TJ ' "`), Type3 (`d0 d1`), colour (`CS cs SC SCN sc scn G g RG rg K k`), shading (`sh`), inline image (`BI`),
XObject (`Do`), marked content (`MP DP BMC BDC EMC`), compatibility (`BX EX`). Anything else → `GtPdfiUnknownOperator`.

### 7.3 Codespace (phase 2)
- Simple fonts: one byte per code.
- Type0 fonts: `/Encoding` `Identity-H`/`Identity-V` → one 2-byte range `<0000>-<FFFF>`; another predefined name → same range plus
  `GtPdfiUnsupportedFeatureFinding`; an embedded CMap stream → the `<lo> <hi>` pairs between `begincodespacerange` and
  `endcodespacerange` (there may be several blocks and **mixed widths**, e.g. `<20>-<7F>` and `<0000>-<1FFF>` in one CMap).
- Splitting a string into codes (PDF 32000-1 §9.7.6.2): at each position try code lengths in increasing order; a code of length n
  matches a range of length n when every byte lies between the range's low and high byte at that position; the first match wins.
  If nothing matches, consume one byte as one code.
- An embedded CMap without any codespace range → the 2-byte range `<0000>-<FFFF>` plus `GtPdfiUnsupportedFeatureFinding`.
- Missing font resource, or a show operator before any `Tf` → treat as a simple font (one byte per code) and report one
  `GtPdfiUnresolvedResourceFinding` per source.

### 7.4 Graphics state (phase 2)
`GtPdfiContentInterpreter` answers the state before and after every operation: CTM, line width/cap/join/miter/dash, stroke and fill
colour space and colour, font and size, text matrix and line matrix, character and word spacing, horizontal scaling, leading,
rise, render mode, and clip depth. `q` saves and `Q` restores the whole state, including font and render mode. `gs` updates the fields
its ExtGState sets (`/LW`, `/LC`, `/LJ`, `/ML`, `/D`, `/Font`) and ignores the others. A form starts with the invoker's state at the `Do`
(CTM = form `/Matrix` × invoker CTM), and the invoker's state is unchanged after it. An appearance starts from the initial state with the
CTM of PDF 32000-1 §12.5.5 (the appearance `/BBox`, transformed by its `/Matrix`, mapped onto the annotation `/Rect`).
Text-matrix advance after a show operator uses glyph widths (`/Widths` with `/FirstChar`; Type0 `/W` and `/DW` of its descendant,
default 1000). When a width is unknown (e.g. standard-14 fonts without `/Widths`), that glyph advances by 0 and the state after the
operation is marked approximate (`isApproximate`); later states stay approximate until `BT` or `Tm` sets the text matrix again.

### 7.5 Attribution (phase 3)
Attribution matches **expected units** (from our operations) with **actual units** (from the backend events) per source.

Expected units — walk the operations of the source in order, with the §7.4 state and a stack of clip counters (one per `q` level,
starting with one):
- `q`: push a counter 0. `Q`: pop it and expect that many `popClip` units, owned by the `Q`. A `Q` with no matching `q` (only the base
  counter left) expects nothing (the block structure of phase 2 has already reported it with `GtPdfiUnbalancedBlockFinding`).
- `W`, `W*`: mark a pending clip.
- painting: `f F f*` → `fillPath`; `S s` → `strokePath`; `B B* b b*` → `fillPath` then `strokePath`; `n` → nothing. Then, if a clip
  is pending: one `clipPath` unit (same owner), increment the current counter, clear the pending clip.
- `Tj TJ ' "`: for each string operand (`TJ`: the strings of its array; `'` and `"`: the last operand), one glyph per code (§7.3,
  with the current font), added to the current **text run** with the current render mode. MuPDF paints the glyphs of a run together.
  A run ends at `ET`, at a `Tr` that changes the render mode (one that keeps it keeps the run), before every other operation except
  `Tj TJ ' " Td TD Tm T* Tc Tw Tz TL Tf Ts q i`, and at the end of the source. An ended run expects, for each paint of its render
  mode in this order, one glyph unit per glyph, owned by the operation that showed it: 0 fill; 1 stroke; 2 fill, stroke;
  3 invisible; 4 fill, clip; 5 stroke, clip; 6 fill, stroke, clip; 7 clip. A run with a clip (modes 4–7) increments the current
  counter once (f15).
- `sh` → `shading`. `BI` → `imageMask` if its dictionary has `/IM true` or `/ImageMask true`, else `image`.
- `Do`: resolve the XObject. Image → `imageMask` if `/ImageMask true`, else `image`; a **masked image** — its `/SMask` is a stream,
  or its `/Mask` is a stream (a stencil mask) — expects `clipImageMask`, then that `image` (or `imageMask`), then `popClip`, all
  three owned by the `Do` (MuPDF clips by the mask first); a `/Mask` array (colour-key masking) stays one `image` unit (`c05`).
  Form → a `clipPath` unit owned by the `Do`,
  then the form's expected units (recursively, with the inherited state, through the phase-2 form invocations; a `Do` that phase 2 did
  not expand gives nothing), then a `popClip` owned by the `Do`. Missing XObject → nothing (phase 2 has reported it).
- At the end of the source: one `popClip` per clip still counted **on any level** — clips set outside any `q` (the base counter) and
  clips of unbalanced `q`s — owned by the source (as `reference/attribute.py` does).
- **Page contents**: if the page's (inherited) `/CropBox` exists and differs numerically from `/MediaBox`, add a `clipPath` before
  everything and a `popClip` after everything, both owned by the page contents source.
- **Annotation or widget sources**: if the annotation is hidden (`/F` has bit 2 = Hidden or bit 6 = NoView, values 2 and 32) → no
  units (its `GtPdfiHiddenAnnotationFinding` already exists from phase 1). Else if `appearanceObjectNum` is not null → the appearance is invoked like a form:
  `clipPath`, the appearance's units, `popClip` — clip units owned by the appearance source. Else → no expected units; every actual
  unit of this source is unattributed, and **if the source has at least one event** the annotation gets
  `GtPdfiSynthesizedAppearanceFinding` (Info) — an annotation without appearance and without events renders nothing and gets no
  finding.

Actual units — walk the events in order: a text event gives one unit per glyph, kind `glyph` + its mode, except for glyphs with gid −1
(`GtPdfiCharacterContinuation`s): when `/ToUnicode` maps one code to several characters, MuPDF reports the code as one glyph and one
gid −1 glyph per extra character, at the same origin. Such a glyph continues the text of the glyph before it, has no area and is no unit
(f12; counting it would shift the owners of every later glyph); a `popClip` marker gives
`popClip`; other markers give no unit (they still appear in views); every other event gives one unit of its kind.

Alignment — run Myers (§8.3) on the two sequences of unit kinds. Matched pairs give each actual unit its owner. Unmatched actual units
are unattributed (`GtPdfiUnattributedEventsFinding`, one per source with a count); unmatched expected units are unrendered
(`GtPdfiUnrenderedOperationsFinding`, one per source with a count).

Facts this must reproduce: every fixture fully attributed; the `unattributedUnits` of every corpus source in `corpus/corpus-facts.json`.
Corpus totals (the 22 documents of `corpus-facts.json`): 8 098 actual units, 0 unrendered, 28 unattributed in two sources, both
synthesized appearances — `c07-annotations.pdf` widget 14 (a text field without `/AP`) 21 and widget 24 (an unsigned signature
without `/AP`; MuPDF draws a "SIGN" tag) 7. `reference/attribute.py` implements exactly these rules.

### 7.6 Operator cross-check (phase 2)
For every page: take the tokenized page-contents operations (not forms); rename `SC`→`SCN`, `sc`→`scn`; replace a `gs` by one `d`
when its ExtGState has `/D` as a two-item array (the §7.4 test), and drop every other `gs`; drop `"` (§4.3: the extractor never
reports it); drop operators not in the schema's `operatorName` enum (this drops `BI` and unknown operators); drop `Do` whose XObject
is not an image. The resulting names must equal the dump's `operatorNames`; otherwise `GtPdfiOperatorCrossCheckFinding` with the index
of the first difference. Fact: 0 differences on all fixtures and on all 33 corpus pages (`c13-double-quote.pdf` has `"`,
`c14-extgstate.pdf` has two ExtGStates with `/D` and one with only `/Font`).

### 7.7 Areas (phase 3)
- Path events, image events, image-mask events: their `bbox`.
- A glyph: the glyph-space rectangle x ∈ [0, `advance`], y ∈ [−0.2, 0.8], transformed by its `trm`; the area is the bounding box of the
  four transformed corners. Example: f2's `H` (`trm` [12 0 0 −12 20 50], advance 0.722) → [20, 40.4, 28.664, 52.4].
- A text event: the union of its glyph areas. A shading event: the page `bounds` (MuPDF does not report the shaded area).
- Markers have no area. The area of an owner = union of the areas of the actual units matched to it.
- Point query: only matched units count (an unattributed unit has no owner to answer, D-029); a unit is hit when its area contains the point; owners are listed topmost first (last emitted unit first), each once.

### 7.8 Text from fonts (phase 7)
The text of a shown code comes from its font alone (PDF 32000-1 §9.10.2), so that changed text can be read without a backend. The
rules are what mutool 1.25.0 does; `reference/text.py` implements them, and `text-encodings.json` holds their tables.
1. **`/ToUnicode`** (any font, when the entry is a stream): tokenize its decoded bytes with `GtPdfiContentTokenizer`, as for codespace
   ranges (§7.3). Read the operands of every `endbfchar` operation in pairs `<source> <destination>`, and of every `endbfrange`
   operation in triples `<low> <high> <destination>`. Other operators (`usecmap`, `begincidrange`, …) are ignored.
   - A source is matched by its **value**: its bytes read as an unsigned big-endian integer, whatever their number. So `<0045>` maps
     the 1-byte code `45` (f20). A later entry replaces an earlier one with the same value.
   - A destination is UTF-16BE: two bytes per unit, a surrogate pair is one character, an unpaired surrogate is U+FFFD. It can hold
     several characters (`<00660069>` gives `fi`). An empty destination, or one with an odd number of bytes, is no entry: the code
     falls through to rule 2 (f20 `<44>`).
   - `endbfrange` with a string destination: the code `low + k` maps to the destination whose **last unit** is increased by k, modulo
     65536 (`<70> <72> <00FE>` gives U+00FE, U+00FF, U+0100). With an array destination: the k-th string of the array; none when the
     array is shorter or that item is not a string. A range of more than 65 536 codes is ignored.
2. **Encoding** (simple fonts only, for a 1-byte code that rule 1 does not map):
   - The **base encoding** is the one that `/Encoding` names, or that the `/BaseEncoding` of an `/Encoding` dictionary names:
     `WinAnsiEncoding`, `MacRomanEncoding` or `StandardEncoding`. Any other name is no base encoding. Without either entry (no
     `/Encoding`, or a dictionary without `/BaseEncoding`), a Type1 or MMType1 font whose `/BaseFont`, after a subset prefix such as
     `ABCDEF+`, is not `Symbol` or `ZapfDingbats` uses `StandardEncoding`. Every other font has no base encoding: TrueType and Type3
     fonts, and Symbol and ZapfDingbats, keep their built-in encodings in the font program (f21 `/F5`, `/F6`).
   - The texts of the base encodings are the tables `encodings` of `text-encodings.json`: 256 entries each, `null` for no text. They
     are PDF 32000-1 Annex D as MuPDF applies it. WinAnsi gives `•` for its unused codes 7F, 81, 8D, 8F, 90 and 9D, and a space and a
     hyphen for A0 and AD. MacRoman gives the StandardEncoding text for the codes Annex D leaves free in MacRoman. Codes below 20 have no
     text.
   - `/Differences` (an array of integers and names) change the base encoding. An integer sets the next code; each name maps that
     code, and the code after it comes next. A name is read up to its first `.` (`eacute.sc` is `eacute`). Its text is the one in the
     table `names` of `text-encodings.json` (the 229 names of the standard Latin character set). A name `uniXXXX` or `uXXXX`, with
     exactly four hex digits in either case and not a surrogate, gives that character. Any other name leaves the code **without
     text**, also when the base encoding had one (f21 `f_i`, `square`).
3. A Type0 font uses only rule 1: a code its CMap does not map has no text (f20 `<0047>`). A missing font (§7.3) gives no text.

Model: every font answers its `textMap`, built when the font is created:
- `GtPdfiCMapTextMap` (rule 1);
- `GtPdfiEncodingTextMap` (rule 2);
- `GtPdfiFallbackTextMap` (rule 1, then rule 2, for a simple font with `/ToUnicode`);
- the null object `GtPdfiNoTextMap`.

A text map answers `textOf: aCode` with a `GtPdfiCodeText` or the null object `GtPdfiNoCodeText`. A `GtPdfiCodeText` holds the code
value, the text as a `String` and its origin: `ToUnicode`, the name of the base encoding, or `Differences`. A text map also answers
`codeTexts`, all its entries sorted by code value. The tables are literal class-side methods of `GtPdfiTextEncodings`; the image never
reads `text-encodings.json`, and an example checks that the two are equal.

**Agreement with MuPDF.** Wherever a font gives a code a text and the code's glyph unit is matched to a glyph (§7.5), the text equals
MuPDF's: the glyph's `unicode`, followed by those of its character continuations. `GtPdfiDocument>>textAgreement` checks this: it
answers a `GtPdfiTextAgreement`, which counts the matched glyph units it compared and holds a `GtPdfiTextMismatch` (the expected
glyph unit, the font's text, MuPDF's text) for each difference. Both have Summary views, the agreement also a Mismatches view. Facts (`reference/text.py`): 0 differences over the
fixtures (195 codes compared) and over the 22 corpus documents (7 785 compared; 8 codes without text, in the CID fonts of
`c02-text.pdf`, which have no `/ToUnicode`).

### 7.9 Memory (phase 7)
How big the object graph of a document, a page or a diff is, and where the space goes. A deep-traversal library is too slow for
this: DeepTraverser's `DTObjectGraphTraversal` walks only about 11 000 objects per second, and a document of a few hundred
pages with a mutool backend has millions of objects.

**The walk** (`GtPdfiMemoryWalk`):
- It is depth-first, with an explicit stack and one `IdentitySet` of visited objects. Nothing else is kept per object.
- It counts every object it reaches once, with `sizeInMemory`, per class. It does not count immediates, `nil`, `true`, `false`,
  classes and symbols, which the image shares.
- It enters an object (reads its slots with `instVarAt:` and its indexed fields with `basicAt:`) only when its class is in a package
  whose name starts with `GtPdfi`, or is one of `Array`, `OrderedCollection`, `SortedCollection`, `Dictionary`, `IdentityDictionary`,
  `Set`, `IdentitySet`, `Bag`, `Association`, `Point`, `Rectangle`, `Interval`. Other objects (a `FileReference`, a string, a byte
  array, a number) are counted but not entered.
- A walk may be given **stops**: objects that it neither counts nor enters, because another part counts them.

**Parts**, walked in this order with one shared visited set, so that each object is counted in the first part that reaches it. The
**boundaries** of a document are its pages, page dumps, renderings with their source renderings, rasters and its dump; every walk stops at the boundaries that
are not its own roots.

| Part | Source | Roots |
|---|---|---|
| Document | object model | the document (scan, object tables, structure, fonts, findings) |
| Rasters | PNG rasters | the raster of every page dump (`GtPdfiRaster` and its PNG bytes) |
| Backend objects | other mutool data | the dump (manifest, backend object table, streams) |
| Page contents | object model | each page (contents, operations, graphics states, annotations) |
| Glyphs | mutool glyphs | the events with glyphs of each page dump (text events, glyphs, their matrices and strings) |
| Other backend events | other mutool data | each page dump (sources, path, image and marker events) |
| Attribution | other mutool data | each page rendering (units, matches, areas) |

Without a backend the mutool parts and the rasters hold only their null objects.

**Measurement** (`GtPdfiMemoryMeasurement`): the parts, walked completely (about 190 000 objects per second, so a document with millions of objects takes
less than a minute). The measurement of a page first walks its document's Document and Backend objects parts without counting them, and then
shows the page's own Rasters, Page contents, Glyphs, Other backend events and Attribution parts.

**Estimate** (`GtPdfiMemoryEstimate`):
- **Walked completely:** the Document, Rasters and Backend objects parts. They have few objects, and the rasters are exact this way.
- **Walked on a sample:** the four page parts. The sample is every page when there are at most 8. Otherwise it is 8 pages spread
  evenly, the first and the last included: index `1 + (i × (n − 1) / 7) rounded` for i from 0 to 7.
- **Scaled:** each sampled page part, class counts included, by its total weight / its sampled weight. The weights of a page are
  collection sizes, so no walk: Page contents operations + 1; Glyphs events with glyphs + glyphs + 1; Other backend events the
  other events + sources + 1; Attribution glyphs + events + 1.
- **Accuracy:** on a document of a few hundred pages with a mutool backend, the estimate took less than a second, its totals
  were within 3 % of the measurement and each part within 8 %; the measurement took less than a minute.

**Diff**:
- The documents A and B contribute the parts of their estimate (or measurement), prefixed `A: ` and `B: `.
- A part Diff (source `diff`) holds the diff's own objects: object diff, page diffs, diff blocks, operation changes, change categories
  and pixel diffs.
- The Diff part is walked after a walk that does not count both documents' Document parts. It stops at both documents, their
  boundaries, their pages' content sources and their pages' operations.

**API:** `memoryEstimate` and `memoryMeasurement` on `GtPdfiDocument`, `GtPdfiPage` (both answer the page's measurement) and
`GtPdfiDocumentDiff`.

