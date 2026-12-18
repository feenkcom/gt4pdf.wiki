Phase W2 builds this section except the text commands (W3) and the commands of §W5.4, §W5.5 and §W5.7–5.10 (W4).

### W6.1 Geometry and paint
- Points are Pharo `Point`s in PDF user space: points (1/72 inch), origin at the bottom left of the page, y up. Commands and the page
  builder use these coordinates; only the layout (§W8) works top-down and converts (`y = page height − top`).
- `GtPdfwMatrix` (`a b c d e f`; class side `identity`, `translation: aPoint`, `scale: aNumberOrPoint`, `rotation: degrees`
  (counter-clockwise: `cos sin −sin cos 0 0`); `a * b` is the matrix that applies `a` first, then `b`, i.e. PDF's `[a] × [b]`;
  `isIdentity`). Written as its six reals.
- `GtPdfwPath`, immutable, built by `GtPdfwPathBuilder`: `moveTo:`, `lineTo:`, `curveTo: endPoint via: control1 and: control2` (cubic),
  `close`, `rectangle:`. Segments: `GtPdfwMoveSegment`, `GtPdfwLineSegment`, `GtPdfwCurveSegment`, `GtPdfwCloseSegment`,
  `GtPdfwRectangleSegment`. `bounds` answers the rectangle of all its points (control points included). A fill, stroke or clip with an
  empty path, or with a path that does not start with a move or a rectangle, raises `GtPdfwWriterError` (it has no current point to
  paint from); such a path is still a value.
- Colours are Pharo `Color`s. Pharo keeps 10 bits per component: the components written are those `red`, `green`, `blue` answer, by the
  real rule (`Color gray: 0.4` is written `0.3998 0.3998 0.3998`). A colour's `alpha` (8 bits) draws through graphics states (§W5.3).
- `GtPdfwStrokeStyle` (width, cap, join, dash): caps `GtPdfwButtCap` (0), `GtPdfwRoundCap` (1), `GtPdfwSquareCap` (2); joins
  `GtPdfwMiterJoin` (0), `GtPdfwRoundJoin` (1), `GtPdfwBevelJoin` (2); `GtPdfwDash lengths: anArray phase: aNumber` or `GtPdfwDash
  solid`. `GtPdfwStrokeStyle default`: width 1, butt, miter, solid — the PDF initial state.
- Fill rules: `GtPdfwNonZeroRule` (`f`, `W`), `GtPdfwEvenOddRule` (`f*`, `W*`).

### W6.2 Command catalogue
Every command is immutable and answers `description` (§W6.4), `origin` (§W6.7), `bounds` (in its own user space; `GtPdfwNoBounds` for
commands that draw nothing) and `executeOn: aTarget` (double dispatch: `aTarget executeFill: self`, …).

| Command | Carries | Valid | Description |
|---|---|---|---|
| `GtPdfwBeginPageCommand` | page size | outside a page | `begin page 595.2756 841.8898` |
| `GtPdfwEndPageCommand` | — | inside a page, groups balanced | `end page` |
| `GtPdfwBeginGroupCommand` | transform, clip (`GtPdfwClip path: rule:` or `GtPdfwNoClip`) | inside a page | `group matrix 1 0 0 1 10 20 clip rect 0 0 50 50` |
| `GtPdfwEndGroupCommand` | — | inside an open group | `end group` |
| `GtPdfwFillCommand` | path, colour, fill rule | inside a page | `fill rect 72 700 100 50 rgb 0 0 1` |
| `GtPdfwStrokeCommand` | path, colour, stroke style | inside a page | `stroke path 3 segments rgb 0 0 0 width 2` |
| `GtPdfwTextCommand` | glyph run (§W7.3), baseline origin, colour | inside a page | `text "Hello, PDF" SourceSansPro-Regular 12 at 72 620` |
| `GtPdfwImageCommand` | image, rectangle | inside a page | `image 120x80 in 72 200 200 100` |
| `GtPdfwFormCommand` | form, transform | inside a page | `form 3 commands matrix 1 0 0 1 0 0` |
| `GtPdfwLinkCommand` | rectangle (page coordinates), target | inside a page, not in a form | `link 72 616 60 14 to uri https://gtoolkit.com` |
| `GtPdfwDestinationCommand` | name, top y | inside a page, not in a form | `destination "start" top 800` |
| `GtPdfwOutlineCommand` | title, level, destination name | anywhere | `outline 1 "Start" to "start"` |
| `GtPdfwPageLabelCommand` | page label | outside a page | `page label decimal` |
| `GtPdfwInformationCommand` | information | anywhere; the last one wins | `information "Shapes and text"` |
| `GtPdfwDeferredPagesCommand` | count, page size, deferred content | outside a page | `deferred pages 2` |
| `GtPdfwResumeDeferredPageCommand` | the page index of the deferred page in the document (made by the execution, §W5.10) | at finish, outside a page | `resume deferred page 1` |

**Descriptions** follow the table, with these optional parts added in this order where they apply: for fills `[even-odd]` after the
path and `[alpha a]` after the colour (when alpha < 1); for strokes `[alpha a] [cap round|square] [join round|bevel] [dash [l1 l2 …] p]`
after the width (only values different from the default); for text `rgb r g b [alpha a]` after the position when the colour is not
opaque black; for groups always `group matrix a b c d e f` (the identity included), then `clip <path>` when there is a clip, then
`even-odd` when its rule is even-odd; link targets `to uri <uri>` or `to destination "<name>"`; page labels `page label lower roman|decimal
[prefix "p"] [start n]`.

The **content commands** are begin and end group, fill, stroke, text, image, form, link and destination. Outline and information
commands write nothing in the content, also when they come inside a page. A command in the wrong
place raises `GtPdfwCommandError` with the command and the reason, and so does the end of the source while a page is open.

### W6.3 Targets
`GtPdfwTarget` (abstract) has one `execute…:` method per command class and `finish`. `GtPdfwAbstractValidatingTarget` (abstract)
checks commands and writes nothing; it counts the open groups. Its subclass `GtPdfwValidatingTarget` checks the placement rules of §W6.2
and nothing else; `GtPdfwPreviewTarget page: aPageSize` (draws, §W10.1; it starts inside a page) is its subclass. Its other subclass,
`GtPdfwFormValidatingTarget`, checks the commands of a form once, when `GtPdfwForm bounds:commands:` makes it (§W5.5): it rejects the
commands a form cannot hold (page commands, links, destinations, nested forms and the other document-level commands) and checks that
the form's groups are balanced, so a form with a link or an open group cannot be made, and no target checks a form again.
`GtPdfwContentTarget` (abstract) writes content operators and records what each command wrote; it checks every command first, then
writes. Its subclasses are `GtPdfwPdfTarget on: aDocumentWriter` (writes PDF, §W6.4; it checks with a `GtPdfwValidatingTarget`) and
`GtPdfwFormTarget` (writes a form's content the first time the form is drawn, §W5.5; it checks nothing more).

### W6.4 Bytes written by the PDF target (exact; the facts assert them)
Every operator is written on its own line ending with LF, operands separated by one space, numbers by §W4.2.

**Comment lines (readable mode).** Every content command first writes `%`, a space, its 1-based index in the execution, a space, its
description, LF. A description is ASCII: the command's word (`fill`, `stroke`, `text`, …) and its operands as the table of §W6.2 shows,
numbers by the real rule; a rectangle as `x y width height`; a path that is one rectangle as `rect …`, otherwise `path <n> segments`;
text between `"` with every character outside `16r20`–`16r7E`, and `"` and `\`, written `\u` and four (or six) uppercase hex digits.
A URI is written as in its annotation (percent-encoded, §W4.2 rule 4); every other quoted string (destination names, outline and
information titles) follows the rule for text. Never `printString`, never CR or LF inside.

**The state tracker** (`GtPdfwGraphicsStateTracker`) knows the fill colour, stroke colour, fill and stroke alpha, the stroke style and
the font with its size in effect (a `GtPdfwTextFont`, resource name and size, or `GtPdfwNoTextFont` before the first `Tf`). A page starts from the PDF initial state (black, black, alpha 1, default stroke style, no font); a
**form starts from an unknown state**: there, the first value of each is always written. `q` pushes the tracked state and `Q` pops it.
A state operator is written only when the value differs from the tracked one.

| Command | Bytes |
|---|---|
| begin group | `q`; `a b c d e f cm` unless the transform is the identity; for a clip, the path, then `W` (or `W*`) and `n` on two lines |
| end group | `Q` |
| fill | `/GSn gs` (if the fill alpha changed); `r g b rg` (if changed); the path; `f` or `f*` |
| stroke | `/GSn gs` (if the stroke alpha changed); `r g b RG`; `w`; `J`; `j`; `[lengths] phase d` (each if changed); the path; `S` |
| path segments | `x y m`, `x y l`, `x1 y1 x2 y2 x3 y3 c` (control points, then the end point), `h`, `x y w h re` |
| text | `/GSn gs`, `r g b rg` (if changed); `BT`; `/Fn size Tf` (if changed); `1 0 0 1 x y Tm`; `<codes> Tj`, or `[<codes> adj <codes> …] TJ` when an entry has a non-zero adjustment (thousandths of the text size, positive moves left); `ET`. An empty glyph run writes nothing but its comment line and does not use its font |
| image | `/GSn gs` with fill alpha 1 (if the fill alpha in effect is not 1 or unknown); `q`; `w 0 0 h x y cm`; `/Imn Do`; `Q` |
| form | `/GSn gs` with fill alpha 1 (same condition); `q`; `a b c d e f cm` unless identity; `/Fmn Do`; `Q` |
| link, destination | only the comment line |
| begin page, end page, resume deferred page | nothing in the content |

Text and fills share the PDF fill colour; text, fills, images and forms share the fill alpha; the tracker treats each as one value. A page's or form's content is collected in memory
and written as one stream when the page or form ends. Each `GtPdfwCommandRecord` (§W6.7) also keeps the operator tokens the target wrote
for its command, in order (`operators`).

### W6.5 Scripts, page sources and the page builder (the drawing-level fluent API)
`GtPdfwScript` collects commands in order: `commands` answers them as an `Array`, `commandSource` a new `GtPdfwListCommandSource` over
them each time, `GtPdfwScript commands: anArray` makes one from commands. A script keeps all its commands; long drawing-level documents
use a **page source**: `GtPdfwPageSource` (abstract: `size`, `commandsOfPage: index` answering one page's commands, begin and end page
included) is a command source that asks for each page only when the previous one has been taken.

`GtPdfwPageBuilder` is handed to the block of `page:do:`; it holds the current state and creates commands with that state:

```pharo
script := GtPdfwScript new.
script title: 'Shapes and text'.
script page: GtPdfwPageSize a4 do: [:page |
	page
		fillColor: Color blue;
		fillRectangle: (72 @ 700 extent: 100 @ 50);
		strokeColor: Color black;
		lineWidth: 2;
		strokePath: [:path | path moveTo: 72 @ 650; lineTo: 300 @ 650];
		font: GtPdfwFonts sansRegular size: 12;
		text: 'Hello, PDF' at: 72 @ 620;
		linkText: 'gtoolkit.com' at: 72 @ 600 toUri: 'https://gtoolkit.com';
		transform: (GtPdfwMatrix rotation: 30) do: [:group | group fillRectangle: (300 @ 300 extent: 50 @ 50)];
		clip: (72 @ 400 extent: 100 @ 100) do: [:group | group fillRectangle: (50 @ 380 extent: 200 @ 200)];
		image: (GtPdfwRasterImage form: aForm) in: (72 @ 200 extent: 200 @ 100);
		destination: 'start' top: 800].
script outline: 'Start' level: 1 destination: 'start'.
script pdfBytes
```

Builder messages: `fillColor:`, `strokeColor:`, `lineWidth:`, `lineCap:`, `lineJoin:`, `dash:`, `font:size:`, `fillRectangle:`,
`strokeRectangle:`, `fillPath:` / `strokePath:` (a block receiving a `GtPdfwPathBuilder`), `fillPath:rule:`, `text:at:` (a glyph run with
the current font, §W7.3; without a font it raises `GtPdfwCommandError`), `glyphRun:at:`, `linkText:at:toUri:` and
`linkText:at:toDestination:` (the text, then a link over its bounds: from the baseline plus the descent, a negative number, to the
baseline plus the ascent),
`image:in:`, `form:transform:`, `group:`, `transform:do:`, `clip:do:`, `clip:rule:do:`, `link:toUri:`, `link:toDestination:`,
`destination:top:`. A nested builder starts with its parent's state; its changes do not leak out. Script messages: `page:do:`, `title:`,
`information:`, `outline:level:destination:`, `pageLabel:`; each adds its commands at that point of the script. A page source's
`commandsOfPage:` may start with document-level commands (labels, outline, information) before the begin page.

### W6.6 Execution
`GtPdfwCommandSource` (abstract; `next`, `atEnd`, `pendingCommands` (the list source: the rest; others: an empty collection),
`description`, `problems` (the problems found while the commands were made, such as the layout problems of a flow document; most
sources have none)): `GtPdfwListCommandSource`, `GtPdfwPageSource` and `GtPdfwLayoutCommandSource` (§W8.6).

`GtPdfwExecution source:target:recording:` executes commands one at a time:
- `nextIndex` is the 1-based index of the command the next `step` executes; `nextCommand` is that command, taken from the source in
  advance (`GtPdfwNoCommand` at the end); `currentCommand` is the last executed one (`GtPdfwNoCommand` before the first).
- `step` executes `nextCommand`. When the source is at its end, the execution takes its next commands from the deferred pages
  (§W5.10); each is one step with the next index. The step that executes the last command also finishes the target; then `isFinished`
  is true and `nextCommand` is `GtPdfwNoCommand`. `run` steps until finished. `runTo: n` steps while `nextIndex <= n`. `runToEndOfPage`
  steps up to and including the next `GtPdfwEndPageCommand` (or to the end).
- `pageCount`, `currentPageIndex`, `records` (§W6.7), `bytes` (the sink's contents, for memory sinks), `problems` (the target's, then
  the source's).
- `haltPolicy:` (§W10.5): `GtPdfwNoHalt` (default), `GtPdfwHaltBeforeFirstCommand`.

Conveniences, shared by `GtPdfwScript` and `GtPdfwFlowDocument` through their abstract superclass `GtPdfwDocument` (each answers its own `commandSource`: a `GtPdfwListCommandSource`, a `GtPdfwLayoutCommandSource`): `aScript execution` (and `aFlowDocument execution`) answer a finished execution in readable mode with `GtPdfwRecordAll`;
`pdfBytes`, `pdfBytesIn:`, `writeTo:` and `writeTo:mode:` use `GtPdfwNoRecording`.

### W6.7 Recording, provenance and origins
A recording policy decides which pages are recorded: `GtPdfwNoRecording`, `GtPdfwRecordAll`, `GtPdfwRecordPages pages: anInterval`
(1-based). For a recorded page the execution keeps a `GtPdfwPageRecord`: page index, page reference, the decoded content bytes, and one
`GtPdfwCommandRecord` per command from its begin page to its end page (index, command, the byte interval of its bytes in the decoded
content as a 1-based Pharo `Interval` — comment line included; for begin page, end page, resume deferred page and the commands that
write nothing, the empty interval `(k + 1) to: k`, k the content size when the command runs —, its operator tokens, and the object numbers
and kinds written while it ran: the begin page reserves, the end-page command writes the page's objects). A form command's record also holds a `GtPdfwFormRecord` (the form's content bytes and a command record per form command)
the first time the form is written. With `GtPdfwRecordAll`, document-level commands outside pages get records too (`documentRecords`).
Records belong to the execution, not to the document writer.

The records answer both provenance questions: which bytes a command wrote (`aCommandRecord bytes`), and which command wrote a byte
(`aPageRecord recordAt: anOffset`, a 1-based index into the decoded content, like the intervals).

**Origins.** Commands carry their `origin`: `GtPdfwNoOrigin` (script commands), `GtPdfwBlockOrigin` (block, line index; made by the
layout); a block origin asks its block's own origin for its description, its summary and the rest of its chain. A block's origin is `GtPdfwNoOrigin`, or, for a block made from a Lepiter snippet, a `GtPdfwLepiterSnippetOrigin` (snippet, page; §W11.3). An origin answers `summary`, a `GtPdfwOriginSummary`
(block kind and a one-line description; `GtPdfwLepiterOriginSummary` in `GtPdfw-Lepiter` adds the snippet uid, page uid and page
title) that refers to no block, command or figure. Problems keep an origin summary; font codes keep the first command's index;
destinations keep (page reference, top). Nothing long-lived keeps an origin.

