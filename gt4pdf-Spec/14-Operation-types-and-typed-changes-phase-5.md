**Why.** Every operation is a `GtPdfiOperation` today, so a `Tj` and a `cm` show the same views, and every changed operation shows the
same Summary. When one character of a line changes width, every following word of the line moves a fraction of a point: the content
diff reports the text-showing operation with the different character and every text-positioning operation that only places a
following word a little further, all as changed operations. The user cannot see which ones changed text and which ones only moved, nor
which words moved. Phase 5 gives each kind of operation a class with views that show what the operation means, gives changed
operations a class with views that show what changed, and groups the changes of a diff into categories (f11: "text changed 1, text
moved 1", among others).

**Starting point.** Phases 1–4 are implemented. Read `PROGRESS.md` and `DECISIONS.md` first — in particular D-039 (the view Side by side
(operations) on `GtPdfiContentDiff`) and D-040 (the view Side by side on `GtPdfiChangedOperation`, and `GtPdfiOperation>>highlightElement`
and `page`), which the user added after phase 4. Keep everything that works; phase 5 changes existing behaviour only where this section
says so.

**New fixture pair.** `fixtures/f11-typed-a` and `fixtures/f11-typed-b` (source PDFs and dumps, built by `make_fixtures.py
typed_operations`) are new in phase 5; their facts are the f11 sections of `EXPECTED-FACTS.md`, and `reference/optypes.py` reproduces
the phase-5 ones. Earlier examples do not use f11 and must not change.

### 14.1 Rules
1. **The operator chooses the class of the operation.** Every operator answers the class of the operations it heads with
   `operationClass`. Define `operationClass` on the family classes of §7.2 (`GtPdfiTextShowingOperator`, `GtPdfiColorOperator`, …) and
   override it on the effect subclasses where §14.2 puts operators of one family into different types: under the special graphics state
   family `GtPdfiSaveOperator` and `GtPdfiRestoreOperator` (→ block delimiter) versus `GtPdfiConcatenateMatrixOperator` (→ transform);
   under the text state family `GtPdfiFontOperator` (→ font); under the general graphics state family `GtPdfiExtGStateOperator` (→ ExtGState).
   `GtPdfiUnknownOperator` answers `GtPdfiOperation`. `GtPdfiContentTokenizer>>addOperationOf:from:` — the only place that creates
   operations — sends `anOperator operationClass` and instantiates that class with the existing factory
   (`index:operator:operands:range:source:`). No class checks, no name checks, no table from token to class.
2. **The type depends only on the operator**, never on operands or resources: a `Do` is a `GtPdfiXObjectOperation` whether it names an
   image, a form or a missing XObject (its views ask the XObject, §14.4); an operation with malformed operands keeps its type and its
   views show what they can (they never fail, §10).
3. **`GtPdfiOperation` stays** the superclass of every type and the class of the generic operations (`d0`, `d1`, unknown operators). Its
   state, factory, behaviour and views stay. Changed: its Summary gains two rows and its Rendered view highlights the effect operations
   (§14.4).
4. **The operators keep their behaviour** (interpretation, expected units, shown strings, explanations, block roles, cross-check names).
   The operation types add views and the phase-5 queries of §14.3–§14.6 only (§13). The operators may answer data those queries need
   (e.g. the field a `Tc` sets: `fieldsSet` on the effect subclasses), so a type shared by several operators asks its operator instead
   of checking its name (D-043).
5. **Pairing is unchanged** (§8.4.3, by operator name). Both operations of a changed pair therefore have the same operator and the same
   class, and the class of the change is chosen by the A operation alone (§14.5). No fact of phases 1–4 changes.
6. **Views**: the type-specific views come first (priorities 1–9); the existing views keep their priorities (Source 10, Explanation 15,
   Graphics state 20, Operands 25, Summary 30, Rendered 40, Events 45 on operations; Summary 10 and Side by side 15 on changed
   operations). The forward rule of §10 applies to every view here: when a view shows a view of another object it is a `forward` view.
   When the forwarded object can be a null object, that null object must answer the same view selector with an explanatory view
   (§14.4 lists them).
7. **Fixed selectors.** Examples and forward views depend on these names, so use exactly them: `operationClass` (operators);
   `effectOperations`, `effectArea`, `shownCharacters`, `text` (text-showing operations), `changeTo:`, `categoryName` (§14.3–§14.6 on
   operations and operation changes); `effectAreaInA`, `effectAreaInB` (operation changes); `changeCategories` (`GtPdfiContentDiff`);
   the view methods `gtPathFor:` (Path of a path painting operation, the target of the Clip view) and `gtChangeCategoriesFor:` (Change
   categories, the target of the page diff's forward view). Every other selector, including the other view methods, is yours to choose (§0.2).

### 14.2 Operation types
The three classes marked abstract are only superclasses; never instantiate them. Every other class of the table is concrete, also when
it has a subclass: `GtPdfiTextStateOperation` is the class of the `Tc Tw Tz TL Tr Ts` operations and the superclass of
`GtPdfiFontOperation`; likewise `GtPdfiGraphicsStateOperation` (`w J j M d ri i`) and `GtPdfiExtGStateOperation` (`gs`), and
`GtPdfiBlockDelimiterOperation` (`q Q BT ET BX EX`) and `GtPdfiMarkedContentOperation` (`MP DP BMC BDC EMC`). A subclass inherits the
views of its superclass and adds its own.

| Class | Superclass | Operators | Category noun (§14.6) |
|---|---|---|---|
| `GtPdfiDrawingOperation` (abstract) | `GtPdfiOperation` | — (operations that produce rendered units themselves) | — |
| `GtPdfiTextShowingOperation` | `GtPdfiDrawingOperation` | `Tj TJ ' "` | text |
| `GtPdfiPathPaintingOperation` | `GtPdfiDrawingOperation` | `S s f F f* B B* b b* n` | painting |
| `GtPdfiXObjectOperation` | `GtPdfiDrawingOperation` | `Do` | placed object |
| `GtPdfiInlineImageOperation` | `GtPdfiDrawingOperation` | `BI` | inline image |
| `GtPdfiShadingOperation` | `GtPdfiDrawingOperation` | `sh` | shading |
| `GtPdfiStateOperation` (abstract) | `GtPdfiOperation` | — (operations that set graphics-state fields) | — |
| `GtPdfiTextPositioningOperation` | `GtPdfiStateOperation` | `Td TD Tm T*` | text position |
| `GtPdfiTextStateOperation` | `GtPdfiStateOperation` | `Tc Tw Tz TL Tr Ts` | text style |
| `GtPdfiFontOperation` | `GtPdfiTextStateOperation` | `Tf` | text style |
| `GtPdfiGraphicsStateOperation` | `GtPdfiStateOperation` | `w J j M d ri i` | graphics state |
| `GtPdfiExtGStateOperation` | `GtPdfiGraphicsStateOperation` | `gs` | graphics state |
| `GtPdfiColorOperation` | `GtPdfiStateOperation` | `CS cs SC SCN sc scn G g RG rg K k` | colour |
| `GtPdfiTransformOperation` | `GtPdfiStateOperation` | `cm` | transform |
| `GtPdfiPathBuildingOperation` (abstract) | `GtPdfiOperation` | — (operations that build the path a later painting operation paints) | — |
| `GtPdfiPathConstructionOperation` | `GtPdfiPathBuildingOperation` | `m l c v y h re` | geometry |
| `GtPdfiClippingOperation` | `GtPdfiPathBuildingOperation` | `W W*` | clip |
| `GtPdfiBlockDelimiterOperation` | `GtPdfiOperation` | `q Q BT ET BX EX` | structure |
| `GtPdfiMarkedContentOperation` | `GtPdfiBlockDelimiterOperation` | `MP DP BMC BDC EMC` | marked content |
| `GtPdfiOperation` | — | `d0 d1` and every unknown operator | other |

Settled cases: `'` and `"` are text showing (they also move to the next line and `"` also sets the spacing — the Graphics state view
shows that). `n` is path painting (it paints nothing but ends the path and applies a pending clip). `MP` and `DP` mark a point and open no
block; they are marked-content operations whose Block view explains that (§14.4). Where a view shows the type of an operation (the
Summary row `Type`), it shows the category noun of this table (`text`, `text position`, …; `other` for the generic class).

### 14.3 Effect operations and effect areas
Many operations draw nothing themselves (a `Tm`, an `rg`, a `cm`, an `re`): their effect is visible only in the operations drawn after
them. Every operation answers its **effect operations** (`effectOperations`), in content order, all in the same content source (forms
invoked by a `Do` are not followed). Its **effect units** are the rendered units of its effect operations, and its **effect area** the
union of their areas (end of this section). The effect operations are:
- **drawing operations** (`GtPdfiDrawingOperation` subclasses) → the operation itself;
- **path building operations** (`m l c v y h re W W*`) → the first path painting operation (`S s f F f* B B* b b* n`) after it in the
  source, or none;
- **state operations** (`GtPdfiStateOperation` subclasses) → the drawing operations "drawn with this state": let S be this operation's
  own state after (`stateAfter`, §7.4 — defined for every operation, also the first of a source). Walk the operations after it in order;
  **stop** at the first operation whose state after differs from S in any field this operation sets (that operation is not included,
  even if it draws); include every drawing operation passed on the way that **uses** at least one of those fields. A drawing operation that
  uses none of them does not stop the walk; it is simply not included. The walk also ends at the end of the source;
- **block delimiters, marked content and generic operations** → none.

Fields an operation sets (names of the `GtPdfiGraphicsState` fields). Compare a field of two states with `=` on the values its accessor
answers: numbers by value, `GtPdfiMatrix` (CTM, line matrix) by its six numbers (its existing `=`), colours as arrays of components
element by element, the dash as its array (element by element) and its phase (both must be equal), names as strings, the font as the
same object:

| Operators | Fields set |
|---|---|
| `Td TD Tm T*` | line matrix (`TD` also sets the leading, which is not counted here) |
| `Tc`, `Tw`, `Tz`, `TL`, `Tr`, `Ts` | character spacing, word spacing, horizontal scaling, leading, render mode, rise (one each) |
| `Tf` | font and font size |
| `w`, `J`, `j`, `M`, `d`, `ri`, `i` | line width, line cap, line join, miter limit, dash (array and phase), rendering intent, flatness (one each) |
| `gs` | the fields set by the entries its ExtGState dictionary (`source extGStateNamed:`) has, among `/LW` (line width), `/LC`, `/LJ`, `/ML`, `/D` (dash), `/Font` (font and size) — the entries §7.4 applies; a missing ExtGState (the empty dictionary) sets no fields, so the `gs` has no effect operations |
| `CS SC SCN G RG K` | stroke colour space and stroke colour |
| `cs sc scn g rg k` | fill colour space and fill colour |
| `cm` | CTM |

Fields a drawing operation uses:

| Operators | Fields used |
|---|---|
| `Tj TJ ' "` | CTM, line matrix, font, font size, character spacing, word spacing, horizontal scaling, leading, rise, render mode, rendering intent, fill colour space and colour, stroke colour space and colour |
| `f F f*` | CTM, rendering intent, flatness, fill colour space and colour |
| `S s` | CTM, rendering intent, flatness, stroke colour space and colour, line width, line cap, line join, miter limit, dash |
| `B B* b b*` | the union of the two rows above |
| `n` | CTM, rendering intent, flatness |
| `Do`, `BI`, `sh` | CTM, rendering intent |

Consequences worth knowing (all in `fixtures/EXPECTED-FACTS.md`, f11): a `Td` is followed by its `Tj` and stops at the next `Td`, `Tm`,
`T*`, `'`, `"` or `BT` (they change the line matrix); `0 Tc` stays in effect after `ET` and `Q` when they do not change the character
spacing, so it reaches the text of later text objects; a fill colour is not used by `S`, `Do`, `n` or `sh`; a `gs` whose ExtGState sets
the same value as before still has effect operations. `reference/optypes.py <dump>` prints the effect operations of a page.

The **effect area** of an operation (`effectArea`) is the union of the areas (§8.4.4) of its effect operations in its document's
rendering, or `GtPdfiNoArea`. The **effect units** are the rendered units of its effect operations. An operation change answers
`effectAreaInA` (the effect area of its A operation, in A's rendering) and `effectAreaInB` (of its B operation, in B's rendering); the
side without an operation (`GtPdfiNoOperation` of a deleted or inserted change) answers `GtPdfiNoArea`. The own area of §8.4.4 (`area`,
`areaInA`, `areaInB`) does not change: f8's changed `rg` still has an empty own area.

### 14.4 Views of the operation types
Data used by several views:
- **Shown characters** (`shownCharacters`; each a `GtPdfiShownCharacter`: index from 1, code, font, glyph or `GtPdfiNoGlyph`, text) of a
  text-showing operation: split each shown string with the codespace of the font in the operation's state before (§7.3), exactly as the
  attribution walk does (`GtPdfiExpectedUnitWalk>>addGlyphsOf:`: `state font codespace codesOf: string bytes`). A code is the
  `ByteArray` of its bytes, as the split answers it; views show it as lowercase hex in angle brackets (`<65>`, `<0f5b>`), like
  `GtPdfiExpectedGlyphUnit>>codeHex`. The attribution walk creates one expected glyph unit per code, in the same order, owned by the
  operation; the glyph of the k-th code is the glyph of the actual unit matched to that k-th unit (the matched ones are among the
  rendering's `matchesOwnedBy:` the operation), or `GtPdfiNoGlyph` when that unit is unrendered or the page has no rendering
  (`GtPdfiNoRendering`). The **text** of a shown character is the text its font gives the code (§7.8; before phase 7 no code has one); for a code without one, the
  character of its glyph (`unicode`); otherwise U+FFFD. Its **text origin** names where the text came from: the origin of the
  `GtPdfiCodeText`, `glyph`, or `none`. The **text** (`text`) of a text-showing operation is the texts of its shown characters in
  order.
- **Line origin** of a text-positioning operation: the point (0, 0) transformed by its line matrix after (text space → user space of the
  content stream), then by its CTM after (→ default user space), then by the `userToDevice` of the page dump of the page its source
  renders on (→ device space, §4.1; the page of `source rendering`). Without a page dump (no backend, `GtPdfiNoRendering`) the view
  shows the point in default user space (after the line matrix and the CTM only), labelled "user space".
- **Swatch** of a colour: `DeviceGray` [g] → RGB (g, g, g); `DeviceRGB` as it is; `DeviceCMYK` [c m y k] → RGB with r = (1−c)(1−k), g = (1−m)(1−k),
  b = (1−y)(1−k); components clamped to 0..1. Any other colour space has no swatch: show the space name and the components.
- **Transform** of a `cm` with operands a b c d e f: translation (e, f), scale x √(a²+b²), scale y √(c²+d²), rotation atan2(b, a) in
  degrees.
- **Operand meanings** (D-056): every operator answers `operandMeanings`, one short text per operand in the order of its operand names
  (default: none), and `meaningOfOperandAt:` (empty when there is none). They are overridden on the per-operator effect classes whose
  operand names need explaining: `Tm` and `cm` (a, d: scale, 1 = none — for `cm` also "for an image: its width / height in pt"; b, c:
  rotation or skew, 0 = none; e, f: the translation — for `Tm` the line start and the baseline in user space, f upwards), `Td`, `TD`,
  `Tf`, `Tc`, `Tw`, `Tz`, `TL`, `Tr` (the mode values), `Ts`, `w`, `J` and `j` (the values), `M`, `d`, `ri`, `i`, `gs`, and the device
  colours ("level of red, from 0 to 1", from the operand names). Operators that share a class (text showing, path construction) have no
  meanings: their names say enough, and choosing a text by the operator name is not allowed (§1). The PDF operand names themselves stay.
- **The painting operation** of a path building operation: the one element of its effect operations (§14.3: the first path painting
  operation after it), or `GtPdfiNoOperation` when it has none.
- **The path** of a path painting operation: the path building operations (`m l c v y h re W W*`) that come after the previous path
  painting operation of the source (or after the start of the source) and before it — both ends excluded; other operations in between
  (e.g. a colour) are not part of the path. Take them from `source operations` by index.
- **The block** of a block delimiter: the block among `source blocks` (all blocks of the source's block tree, §5.6) whose `opener` or
  `closer` is this operation (identity), else `GtPdfiNoBlock` (an `MP`/`DP`, or a closer that closes no block).
- **The form invocation** of a `Do`: the invocation among `source formInvocations` whose `operation` is this operation (identity), else
  `GtPdfiNoFormInvocation` (an image or missing XObject, or a form `Do` that §5.6 did not expand).
- Resources (all through the operation's content source, so a form's operation uses the form's resources, §7.1): the XObject is
  `source xObjectNamed:` (a `GtPdfiImageXObject`, `GtPdfiFormXObject` or `GtPdfiMissingXObject`); the ExtGState dictionary
  `source extGStateNamed:` (a `GtPdfiDictionary`, empty when missing); the shading is the value of the entry with the operand's name in
  `source resources shadings` (a `GtPdfiDictionary` of the `/Shading` category), resolved; the properties of `DP`/`BDC` are their
  second operand when it is a dictionary, else the resolved value of the entry it names in `source resources properties`; the font of
  `Tf` is the font in its state after (a `GtPdfiFont` or `GtPdfiMissingFont`). A missing value is the absent `GtPdfiNull` of §5.3.

| Class | View (priority) | What it shows |
|---|---|---|
| `GtPdfiOperation` (all) | Summary (30, existing) | adds the rows `Type` (category noun of §14.2) and `Effect operations` (their count) |
| | Rendered (40, existing) | highlights the **effect units** (for drawing operations the same as today); without effect units the whole page, as today. `GtPdfiOperation>>highlightElement` (D-040) answers this picture, so the Side by side of §14.5 shows the same |
| | Operands (25, existing) | gains a last column Meaning: the operand meaning above when the operation has as many operands as the operator names, else empty (D-056) |
| `GtPdfiTextShowingOperation` | Text (1) | the text as one line, then the font resource name and size (state before) and the number of codes. A code without text (§14.4) shows U+FFFD in the text. When none of its codes has a text and there is no rendering (`GtPdfiNoRendering`): instead of the text, "characters unknown without a backend" and the codes in hex |
| | Characters (2) | one row per shown character: index, code (hex), text, Unicode (`U+0065`, 4 or more uppercase hex digits, one per character of the text), text origin, glyph id, advance (the glyph's `advance` in em as the dump gives it, §4.1), origin x and y (the glyph's `origin`, device space); a character without glyph shows no glyph id, advance and origin; items spawn the `GtPdfiShownCharacter` |
| `GtPdfiShownCharacter` | Summary (10) | index, code, text, Unicode, text origin, font, glyph |
| | Glyph (20) | `forward` to the glyph's Geometry (`gtGeometryFor:`); `GtPdfiNoGlyph` answers an explanatory Geometry view |
| `GtPdfiStateOperation` (all subclasses) | Effect (1; 3 for text positioning) | one row per field it sets (§14.3): field, before, after (after in bold when it differs) |
| | Drawn with (2) | the effect operations: index, operator, key (truncated), and the text for text-showing ones; items spawn the operation |
| `GtPdfiTextPositioningOperation` | Position (1) | line matrix before and after, line origin before and after, the move (after − before), the positioned text (the texts of its effect operations joined with one space) |
| `GtPdfiFontOperation` | Font (3) | `forward` to the font's Summary (`gtSummaryFor:`); `GtPdfiMissingFont` answers an explanatory Summary |
| `GtPdfiExtGStateOperation` | ExtGState (3) | `forward` to the ExtGState dictionary's Value tree (`gtValueTreeFor:`) |
| `GtPdfiColorOperation` | Colour (3) | for the side it sets (stroke for `CS SC SCN G RG K`, fill for `cs sc scn g rg k`, §14.3): colour space, components and swatch, before and after |
| `GtPdfiTransformOperation` | Transform (3) | its matrix, translation, scales and rotation; the CTM before and after |
| `GtPdfiPathBuildingOperation` (both subclasses) | Painted by (2) | `forward` to its painting operation's Rendered view (`gtRenderedFor:`); `GtPdfiNoOperation` answers an explanatory Rendered view |
| `GtPdfiPathConstructionOperation` | Geometry (1) | the points it adds in user space (from its operands; `re`: its four corners; `h`: "closes the current subpath") and in device space (as the line origin above) |
| `GtPdfiClippingOperation` | Clip (1) | `forward` to its painting operation's Path view (`gtPathFor:`); `GtPdfiNoOperation` answers an explanatory Path view |
| `GtPdfiPathPaintingOperation` | Path (1) | its path: index, operator, key of each path building operation; items spawn the operation |
| | Painting (2) | fills, strokes, even-odd, closes (the operator's parameters), applies a clip (a `W`/`W*` is in its path), and from its state before the fill colour, stroke colour and line width |
| `GtPdfiXObjectOperation` | XObject (1) | `forward` to the XObject's Summary (`gtSummaryFor:`); `GtPdfiMissingXObject` answers an explanatory Summary |
| | Form operations (2) | `forward` to its form invocation's Operations (`gtOperationsFor:`); `GtPdfiNoFormInvocation` answers an explanatory Operations view (image XObject, missing XObject, or not expanded) |
| `GtPdfiInlineImageOperation` | Image dictionary (1) | one row per dictionary entry (key, value), then a row `data` with the byte count |
| `GtPdfiShadingOperation` | Shading (1) | `forward` to the shading's Value tree (`gtValueTreeFor:`) |
| `GtPdfiBlockDelimiterOperation` (incl. marked content) | Block (1) | `forward` to its block's Operations (`gtOperationsFor:`); `GtPdfiNoBlock` answers an explanatory Operations view ("`MP`/`DP` open no block", or "unbalanced: no matching opener") |
| `GtPdfiMarkedContentOperation` | Properties (2) | `forward` to the properties' Value tree (`gtValueTreeFor:`; `GtPdfiNull` for `MP`, `BMC`, `EMC`); its Summary also shows the tag |

Null objects that a forward view of this section can reach, and the view each must answer (explanatory, never failing): `GtPdfiMissingFont`
and `GtPdfiMissingXObject` — `gtSummaryFor:` (they have only a Description view today); `GtPdfiNoOperation` — `gtRenderedFor:` and
`gtPathFor:`; `GtPdfiNoGlyph` — `gtGeometryFor:`; `GtPdfiNoBlock` and `GtPdfiNoFormInvocation` (new) — `gtOperationsFor:`. `GtPdfiNull`
already has `gtValueTreeFor:` (from `GtPdfiValue`).

### 14.5 Typed changes
**Creation.** In `GtPdfiChangedBlock>>changesOfRun:and:` replace `GtPdfiChangedOperation from: each to: other` by `each changeTo: other`:
the A operation answers a new change of the class its type names (`<class> from: self to: anOperation`, the existing factory), per this
table:

| Operation type | Changed-operation class |
|---|---|
| `GtPdfiTextShowingOperation` | `GtPdfiChangedTextShowingOperation` |
| `GtPdfiTextPositioningOperation` | `GtPdfiChangedTextPositioningOperation` |
| `GtPdfiColorOperation` | `GtPdfiChangedColorOperation` |
| `GtPdfiFontOperation` | `GtPdfiChangedFontOperation` |
| every other type | `GtPdfiChangedOperation` (as today) |

The four new classes are subclasses of `GtPdfiChangedOperation`. An operation without operands (`q`, `B`, `ET`, `W`, `n`, …) is never
changed: equal operators give equal keys. Deleted, inserted and same operations keep their classes (§13).

| Class | View (priority) | What it shows |
|---|---|---|
| `GtPdfiChangedOperation` (all changed) | Summary (10, existing) | adds the rows `Category` (§14.6), `Effect area in A`, `Effect area in B` |
| | Side by side (15, D-040, D-053) | page A next to page B (titles as in the content diff's Side by side), each pane with the **effect units** of its operation outlined in orange (A pane: A's, B pane: B's). **Both panes zoom to the same window**, the union of `effectAreaInA` and `effectAreaInB` (with the zoom of the Rendered view: a margin around it, its larger side about 400 pixels), so both show the same page region at the same scale and a change of size or position stays visible — zooming each pane to its own units would enlarge the smaller side and make unchanged surroundings look moved. When both effect areas are empty, both panes show the whole page |
| | Operand differences (20) | one row per operand position (1 to the larger operand count): name (the operator's operand name when both operations have as many operands as the operator names, else the position, from 1), A key, B key (operand keys of §8.4.1), Δ (B − A when both are numbers, empty otherwise), Meaning (D-056: the operator's meaning of that operand when the operands are named, else empty); differing rows in bold; a missing operand shows `none` |
| `GtPdfiChangedTextShowingOperation` | Text difference (5) | the A text and the B text, each on one line with its changed characters highlighted, then one row per character change (`GtPdfiCharacterChange`): kind (`replaced`, `deleted`, `inserted`), position in A, position in B, A code, text and Unicode, B code, text and Unicode |
| | Changed glyphs (6, D-054) | the visual comparison of the character changes: the two panes and the same window as Side by side (one scale), but outlining only the glyphs of the changed characters — in A the glyphs of the replaced and deleted characters, in B those of the replaced and inserted ones (a missing side outlines nothing). Share the pane-building code with Side by side; f11: only the `e` of `Hello` and the `a` of `Hallo` are outlined |
| `GtPdfiChangedTextPositioningOperation` | Movement (5) | the line origins after the operation in A and B, Δx and Δy (B − A, device space when both pages have page dumps), the positioned text in A and B, and whether the two positioned texts are the same (equal operation keys of the effect operations) |
| | Move map (6, D-055) | the move drawn: an overview with zoom and pan, a true-scale close-up and a legend — see **Move map** below |
| `GtPdfiChangedColorOperation` | Colour difference (5) | the side (fill or stroke), and for A and B the colour space, components and swatch after the operation |
| `GtPdfiChangedFontOperation` | Font difference (5) | one row for A and one for B: resource name, base font, subtype, object number, size; items spawn the font |
| `GtPdfiDeletedOperation`, `GtPdfiInsertedOperation` | Summary (10, existing) | adds the row `Category` |
| | Rendered (15) | `forward` to the Rendered view of the operation that exists |

**Move map** (D-055). Text moves are often far below a pixel (a few hundredths to a few tenths of a point), so neither Movement nor
Side by side shows them. The Move map draws them. Its content, from top to bottom, with no text above the pictures:
1. **Overview**, at first 700 pixels wide: the region around the moved text — the bounding box of both line origins (after the
   operation) and of both effect areas, plus 10 pt on every side, at least 60 pt wide (so a short word keeps its neighbours and gets
   about 11.7 px per pt), centred on that box. Layers, bottom to top: A's page and B's page at half opacity (their
   rasters; nothing when there is no raster — the drawn-geometry fallback of §10 would hide the boxes); a grid in pt with labels (step:
   the smallest number 1, 2 or 5 × 10ⁿ that is at least one eighth of the window width); the effect units of A outlined in blue and those
   of B in orange; a cross at each line origin in the same colours; a red arrow from A's line origin to B's. When the move would be
   shorter than 8 pixels, the arrow is drawn longer by a round factor (the smallest 1, 2 or 5 × 10ⁿ making it at least 40 pixels);
   otherwise it is drawn to scale. No arrow when the move is zero.
2. **Close-up** at true scale, 500 × 250 pixels around the midpoint of the two line origins, showing four times the length of the move
   but at least 1 pt in width; the same grid, boxes and crosses, and the arrow to scale; no page backdrop.
3. **Legend**: a box and a cross sample in each colour with "A: the glyphs this operation positions, and its line origin (x, y)" and
   the same for B; an arrow sample with the move and how the arrow is drawn in each picture ("drawn 50 times longer than the move" or
   "to scale"); both scales ("1 pt = … px") and whether B's page lies at half opacity over A's or there is no raster; the interactions;
   that positions are in pt in device space (user space without a page dump, §14.4).

Each picture shows, over its bottom right corner, a **pointer readout**: the page point under the mouse pointer and its offset from A's
line origin, in pt. Interactions on the overview: **zoom out** (× 2/3), **zoom in** (× 3/2) and **back to the start** are view actions
(`actionButtonIcon:tooltip:action:`, icons `zoomout`, `zoomin`, `zoomtofit`); zooming keeps the overview's centre and pixel size and
changes how much of the page it shows. **Dragging** the overview pans it: the drawing follows the mouse, and when the drag ends the
window moves by the dragged distance and everything is redrawn (grid, labels, arrow factor, legend). A **double-click** centres the
overview on that point. The view method holds no state: its stencil answers the view content element, which keeps the starting and the
current overview and redraws itself; each action reaches it with `[:aButton :aTab | aTab viewContentElement zoomBy: 3 / 2]` (the GT idiom
of `PP2Node>>gtGraphFor:`). Rebuilding the view (a new stencil value) gives a new element; every element and every picture creates its
own children, so nothing is added to two parents.

**Character changes** (Text difference): run Myers (§8.3, same tie-break) on the codes of the A and B shown characters (keys: the code in
hex). Take each **maximal** run of consecutive non-same steps (deletions and insertions with no same step between them), as
`GtPdfiChangedBlock>>changesOfRun:and:` does for operations. Within a run, pair the k-th deleted character with the k-th inserted
character (k from 1) as `replaced`; the deleted characters left over are `deleted`, the inserted ones left over `inserted`. Positions are
the characters' indexes (from 1) in A and in B; a deleted change has no B position and an inserted one no A position. The changes are
listed run by run in diff order; within a run, the replaced ones first (in order), then the deleted, then the inserted. f11: codes
`<48> <65> <6c> <6c> <6f>` → `<48> <61> <6c> <6c> <6f>` give one run (delete `<65>`, insert `<61>`), so exactly one `replaced` change at
position 2 in A and B (`e` → `a`).

### 14.6 Change categories
Every differing operation change answers its **category name** (`categoryName`). The differing operation changes of a content diff are
the existing `GtPdfiContentDiff>>differingOperations`: the changed, deleted and inserted operation changes of all its block changes —
including the deleted operations of deleted blocks and the inserted operations of inserted blocks, and none of moved or same blocks (the
counting rule of §8.4.3). The name comes from the category noun of its operation's type
(§14.2; for a deleted change the type of its A operation, for an inserted change the type of its B operation):
- changed: `<noun> changed` (e.g. `colour changed`), with one exception: a changed text-positioning operation is `text moved` (not
  `text position changed`);
- deleted: `<noun> deleted`; inserted: `<noun> inserted` (e.g. `text position deleted`, `text inserted`).

f11 has 15 categories, among them `text changed 1` and `text moved 1` (`fixtures/EXPECTED-FACTS.md`). Same operations have no category.

`GtPdfiChangeCategory` (name, its changes in diff order, and the content diff it belongs to — D-057). `GtPdfiContentDiff` answers `changeCategories`: one per category name, sorted
by change count descending, then by category name (the whole name, e.g. `text changed`) in code-point order.

| Object | View (priority) | What it shows |
|---|---|---|
| `GtPdfiContentDiff` | Change categories (25, `gtChangeCategoriesFor:`) | name and count of each category; items spawn the `GtPdfiChangeCategory` |
| `GtPdfiPageDiff` | Change categories (25) | `forward` to its content diff's Change categories (`gtChangeCategoriesFor:`) |
| `GtPdfiChangeCategory` | Changes (10) | its changes, with the shared operation-change list builder |
| | Side by side (5, D-057, D-058) | a fit diff picture (below) of both whole pages with the effect area of each change of the category in A and in B as one orange layer (label: the category, e.g. `text changed 26`), followed — when a change of the category is a changed text-showing operation (`hasChangedGlyphs`) — by a red layer `changed glyphs` of the changed-glyph areas (next row); nothing else (no moved blocks, no pixel cells). With the toggle row and the four actions |
| | Side by side (changed glyphs) (6, D-057, D-058) | the same fit scaling with a single orange layer of each change's changed-glyph area, but **no toggle row and no actions** (the picture alone): every operation change answers `changedGlyphAreaInA`/`InB` (its effect area); a changed text-showing operation overrides them with the union of the areas of its changed glyphs (the glyphs of Changed glyphs, §14.5), so `text changed` shows only the characters that changed |
| shared builder `GtPdfiViewSupport class>>operationChanges:on:title:priority:` | — | gains a `Category` column, so Operation changes, block changes' Operations and Changes all show it (empty for same operations) |
| `GtPdfiContentDiff` Side by side (10) and Side by side (operations) (11) | — | each differing operation is outlined on its **effect area** in A and in B (`effectAreaInA`, `effectAreaInB` on operation changes) instead of its own area. Since D-058 both are fit diff pictures; since D-060 Side by side has one layer of all operations and the pixel cells, and Side by side (operations) one layer per change category, the moved blocks and the pixel cells hidden (below) |
| `GtPdfiPixelDiff` Pixel cells (10, D-058) | — | a fit diff picture with the single magenta layer `pixel cells <n>` (the cell areas, the same in A and in B) |
| `GtPdfiDiffPicture` | Picture (1, D-058) | the picture of its presentation with the toggle row and the four actions |

The page diff's Side by side, Side by side (operations) and Pixel cells stay `forward` views of the content and pixel diff views; a
forward view shows the actions of the view it forwards to, so they get the toggles and the four actions without code of their own.

**Diff pictures (D-058).** The diff side-by-side views show **all differences at once**: both pages scaled together to fit the
available size, each kind of difference a layer that can be shown or hidden, and actions that open the other presentations.
- `GtPdfiOverlayLayer` (`label:color:areasInA:areasInB:`, shown; `label:color:areasInA:areasInB:shown:`; `hidden` answers the same
  layer hidden — D-060): one group of outlines drawn on both pages. The class answers a palette of
  seven colours (orange, green darker, purple, cyan darker, brown, yellow darker, pink) and `colorAt: anInteger`, which cycles through it.
  `toggleButtonFor: someElements` answers a button with a 12×12 swatch of the layer's colour as icon and the label as text; a click hides
  the elements of the layer (on both pages) when any is visible and shows them otherwise, and the swatch turns very light grey while
  they are hidden (the aptitude overrides a label colour, hence the swatch). A hidden layer starts with its elements hidden and a grey swatch.
- **Layers of a content diff** (D-060). Side by side (`picture`) is the overview with two layers: `operations <n>` in orange — every
  differing operation on its effect area and every moved block on its area, in A and in B; `n` counts the operations (the differing
  ones plus those of the moved blocks); no layer when nothing differs or moved — and the pixel diff's layer (`pixel cells <n>` in
  magenta; `GtPdfiNoPixelDiff` answers no layer). Side by side (operations) (`operationsPicture`) splits the operations: one layer per
  change category in `changeCategories` order, the n-th coloured `colorAt: n`, labelled with the category (e.g. `text moved 1`), its
  areas the effect areas of its changes; then `moved blocks <n>` in blue on the moved block changes' areas in A and in B (no layer when
  no block moved); then the pixel diff's layer, **hidden** until its toggle is clicked.
- `GtPdfiDiffPicture` (abstract; `pageA:pageB:layers:`) answers `element`: on a white background the toggle row (a flow of one button
  per layer) above the picture of its presentation. Every build makes its own collections of layer elements, so a toggle hides only the
  outlines of its own picture; opened presentations start with every layer as it starts (shown, or hidden for a hidden layer), not as
  toggled in the picture they were opened from. `elementWithoutToggles` answers the picture alone,
  on white. Each page is drawn by `GtPdfiRendering>>layeredElementWith:collecting:within:` (the window of the
  presentation; the whole page except in the fit one) — the rendering's page canvas (raster or drawn page, as in the
  Rendered view, §10) with one full-size group element per layer holding the outlines of its areas in its colour; `GtPdfiNoRendering` answers its rendered element
  (no outlines).
- Four presentations, the subclasses: `GtPdfiFitDiffPicture` (both pages side by side, A left and B right, without titles — they would
  scale down with the pages — inside one `BlScalableElement` with `fitAll`: no scrolling; both pages are cropped to one window, everything
  drawn on either page and every layer area with a 10 pt margin, so that they use as much of the view as possible and stay aligned);
  `GtPdfiFullSizeDiffPicture` (the two scrollable full-size panes of `GtPdfiViewSupport sideBySide:title:and:title:`, the views before
  D-058); `GtPdfiPageADiffPicture` and `GtPdfiPageBDiffPicture` (one page at full size, scrollable, with its own side's areas).
  `asFit`, `asFullSize`, `asPageA`, `asPageB` answer the same pages and layers in another presentation.
- **Actions.** `withActions: aView` adds four label actions, `A`, `B`, `Full size` and `Fit`, each spawning that presentation
  (`[:aButton | aButton phlow spawnObject: self asPageA]`, …). The views build the picture in the stencil and add its actions:
  `(self picture withActions: aView explicit) title: 'Side by side'; priority: 10; stencil: [self picture element]`.
- Facts (layers in order): f11's `picture` has one layer, `operations 18` (18 areas per side); its `operationsPicture` the 15 category
  layers of f11 (`graphics state changed 2` orange, `structure inserted 2` green darker, `text style changed 2` purple, …,
  `text style inserted 1` pink, `transform changed 1` orange again — the palette repeats after seven); neither has a moved-block or pixel
  layer (fixture dumps have no raster). f7: `picture` `operations 5` (the five operations of the moved block, one area per side),
  `operationsPicture` `moved blocks 1` (blue). f8 (fixture dumps): `picture` `operations 1`, `operationsPicture` `colour changed 1`; f8's
  pixel diff at raster scale 1 (`GtPdfiDiffExamples>>f8PixelDiff`): `pixel cells 16` (magenta, 16 areas per side). f11's `text changed`
  category: `text changed 1` (orange) and `changed glyphs` (red).

**Cell diffs (D-061).** A differing cell of the pixel diff (§8.4.5) can be compared pixel by pixel.
- `GtPdfiPixelDiff>>cellDiffs` decodes both rasters once (depth 32) and answers one `GtPdfiCellDiff` per cell, in `cells` order:
  the pixel diff, the cell (`i @ j`), its extent in raster pixels (16 × 16, smaller at the right and bottom edges of the raster) and the
  pixel words of the cell in A and in B, row by row. `area` is the cell's device area (`GtPdfiPixelDiff>>areaOfCell:`, the formula of
  `cellAreas`). `GtPdfiPixelComparison` (point in raster pixels, word in A, word in B) compares one pixel: `isSame` (R, G and B, as
  §8.4.5), `deltas` (B − A for red, green, blue), `largestDelta`, `hexA`/`hexB` (`#RRGGBB`) and a one-line `description`.
- Views of `GtPdfiPixelDiff`: Cells side by side (15) — one row per cell diff: i, j, thumbnails of the cell in A, in B and of the
  difference (3 screen pixels per raster pixel, magnified without smoothing), the number of differing pixels and the largest difference;
  a row spawns the cell diff. Cells (20) stays.
- Views of `GtPdfiCellDiff`: Side by side (1) — A, B and the difference next to each other at 16 screen pixels per raster pixel (each
  raster pixel a sharp square), scaled together to fit the view (`BlScalableElement fitAll`), each in a light frame under its title; the
  differing pixels are outlined in magenta in A and B; in the difference, equal pixels are light grey and differing ones magenta,
  stronger the more they differ; a readout over the bottom right corner describes the pixel under the pointer (position, both values,
  B − A) and a click on a pixel spawns its `GtPdfiPixelComparison`. Pixels (2) — the differing pixels: x and y in raster pixels, a swatch
  and the hex value in A and in B, B − A per channel. Context (3) — the page around the cell in A and in B (the Rendered zoom of the
  cell's area, the cell outlined), scaled together to fit the view.
- View of `GtPdfiPixelComparison` (D-062): Side by side (1) — the pixel's position in raster pixels above three 120 × 120 swatches: A
  and B, each with its hex value and its red, green and blue values, and `B - A` in the colour the difference map gives the pixel, with
  B − A per channel (or `the same`) and the largest difference. A representative built from the f8 facts (pixel (10, 140), `#0000FF` →
  `#FF0000`) joins the diff representatives, so it does not need mutool.
- Facts: f8's pixel diff at raster scale 1 has 2 500 differing pixels in its 16 cells (the 50 × 50 rectangle); its first cell diff is
  cell (0, 8), 16 × 16, 24 differing pixels, the first at (10, 140), every one `#0000FF` → `#FF0000`, largest difference 255.

### 14.7 Examples (phase 5)
Class `GtPdfiOperationTypeExamples`; documents of f11 as every fixture document (§11.2, `GtPdfiDumpBackend` on the fixture dump). Each
example answers what it checks; assert the facts of `fixtures/EXPECTED-FACTS.md` ("Phase-5 facts on f11" and "Phase-5 facts on the
other fixtures") exactly:
- the operation classes of f2, f11 a (every operation) and the f5, f10 operations listed;
- the effect operations of f2, f11 a and f11 b (every operation listed there);
- the shown characters of f2's `Tj` (operation index 10) and of f11 a's operation index 13 (`<48656c6c6f> Tj`) — operation indexes are
  0-based, as everywhere in `EXPECTED-FACTS.md`;
- the f11 content diff facts (changed, deleted, inserted operations as listed) and the class of every changed operation;
- the text difference, movement, colour difference (f11 and f8), font difference and operand differences (`cm`, `re`, `Tc`) of f11;
- the Move map scales of f11's changed `Td` (overview, after one zoom in and after back to the start; close-up);
- the effect areas of f11's changed `Td` and `rg` (equal to the areas of the operations named there);
- the change categories of f11, f8 and f7 (none);
- f8's first cell diff (`GtPdfiDiffExamples>>f8CellDiff`, D-061; without mutool it answers the null pixel diff, as `f8PixelDiff`).

The f11 byte-scan, event and attribution facts are given for reference; phase 5 does not need scan, document or attribution examples for
f11 beyond what the content diff needs.

`GtPdfiCorpusExamples>>corpusPhase5`: the change-category facts of the corpus pairs (the pairs of `pairFacts` that have the fact
`page 1 change categories`, §11.2), as a corpus check like `corpusPhase4` (one fact per pair, key `page 1 change categories`; value: the category names in code-point order, each
followed by a space and its count, joined by `, ` — the format of `GtPdfiCorpusCheck class>>countsString:` (D-038), e.g.
`text changed 1, text moved 1`). All four corpus pairs (`p1`–`p4`) have change-category facts; those of `p2` and `p3` are empty.

`GtPdfiViewsExamples`: both f11 documents join rule 1 of §11.3; every new class with views gets a representative (the coverage guard
enforces it), e.g. one f11 operation of each type, the four typed changes and a generic changed operation of f11, f11's deleted `d` and
inserted `g`, a `GtPdfiShownCharacter`, a `GtPdfiChangeCategory`, a `GtPdfiDiffPicture` (f11's `picture asPageA`, D-058), a `GtPdfiCellDiff`
(`f8CellDiff`, among the diff representatives, D-061),
`GtPdfiNoFormInvocation` (f11's image `Do`), and `GtPdfiNoBlock new` and
`GtPdfiNoGlyph new` as null-object representatives (no fixture has an `MP` or an unbalanced closer).

### 14.8 Order of work
Follow the milestones of §0.6 (5.1 … 5.7). Run the existing examples after 5.1: introducing the types must not change any fact of phases
1–4. Log in `DECISIONS.md` every place where you read a rule of this section in a way another reader might not.

