### W10.1 Preview
`GtPdfwPagePreview` holds a page size and content commands; `GtPdfwPreviewTarget page: aPageSize` executes a script's or a record's content
commands into one. Page preview views build their preview from the current page record's content commands. `GtPdfwPagePreviewElement` (a
`BlElement`; height = width × page height / page width, default width 400; `pixelsPerPoint:` sets the scale) draws it on its Sparta canvas
(Sparta-Core API: `aCanvas path`, `moveTo:`, `lineTo:`, `curveVia:to:` (quadratic), `curveVia:and:to:` (cubic; note the end point comes
last there), `close`, `finish`; `aCanvas fill paint:; path:; draw`; `aCanvas stroke paint:; path:; width:; draw` with caps, joins and
dashes; `aCanvas transform by: [:t | …] during:`; `aCanvas clip by: aPath during:`): a white page; fills and strokes with their colours
and alpha; text as the glyph outlines of §W7.7, scaled by `size / unitsPerEm`, placed along the advances of §W7.3; raster images as their form
(JPEG images decoded with `ImageReadWriter formFromStream:`, a gray box when that fails), drawn under a local flip so they are upright;
forms by replaying their commands under their transform, clipped to their bounds; groups as transforms and clips. Everything is drawn
under one flip (y down) and a scale that fits the page into the element. Link rectangles and destination markers are an overlay that can
be toggled. A highlighted command has its `bounds` outlined in red under the transforms of the groups open at that point. The preview
never needs the PDF bytes; examples draw it headless with `Bloc preferableSpartaCanvas extent:` and `fullDrawOnSpartaCanvas:`.

### W10.2 The PDF of the current page
`anExecution currentPageExecution` answers a new, finished execution (memory sink, readable mode, `GtPdfwRecordAll`) of: a begin page
of the current page's size, the page's recorded content commands so far, one end group per open group, and an end page; its `bytes`
are the PDF of the current page. Outside a page it uses the last ended page; before the first page, or when the page is not recorded,
it answers a `GtPdfwNoPageExecution` (its view says why), which has no bytes: callers use `ifPageExecution: aBlock ifNone: aNoneBlock`.
The running execution is not changed. Font codes and object numbers differ from the real document's; the command records of the
running execution give the real bytes.

### W10.3 The command player
`GtPdfwPlayer on: aScript` (or a page source, or a flow document) materializes the commands **once** into a list (for a flow document,
`asScript` of it: so use it on a chapter, §W10.7, not on a whole book), with the problems found while they were made (for a flow
document, those of the layout and of the chapter source, §W6.6), and keeps its current execution (memory sink, readable mode,
`GtPdfwRecordAll`, PDF target) over that list; every execution of the list reports those problems with its own. Messages: `step`, `stepBack` (a new execution `runTo: nextIndex − 2`; nothing at
`nextIndex = 1`; after the end it goes back to the last command), `runToEndOfPage`, `runTo:`, `restart`, `execution`. Stepping back gives
exactly the earlier state, because the list and the writer are deterministic. The player has an `announcer` and announces
`GtPdfwPlayerStepped` after every change; its views are forward views to its current execution's views with `updateWhen: GtPdfwPlayerStepped
in: self announcer` (verify that forward views update; if not, the player's views are its own views over the current execution, and you log
the decision). Actions: Step, Back, End of page, Restart; `GtPdfw-Tools` adds Render with mutool (the current page's PDF through
`GtPdfiDocument bytes:name:backend:` with `GtPdfiMutoolBackend rasterScale: 1`, then its page's raster view; without mutool the action
says so) and Inspect PDF (§W10.4 on the current page's execution).

### W10.4 The inspector link (GtPdfw-Tools)
`GtPdfwInspection execution: aFinishedExecution` builds `GtPdfiDocument bytes: anExecution bytes name: 'GtPdfw' backend: GtPdfiNoBackend
new` (or a mutool backend when asked and available) and maps each `GtPdfiOperation` of a recorded page to the `GtPdfwCommandRecord` whose
byte interval contains the operation's range in the decoded content stream, and each operation of a form drawn on a recorded page to the
form record's command record. It answers, per command record, its operations, and per operation, its command record. Views: Commands
(index, command, operators written, operations found) and Pages (forward to the document's Pages view). `anExecution inspection` answers
it.

### W10.5 The debugger
**Design** (the standard GT debugger, one window, live). `anExecution debug` sets `GtPdfwHaltBeforeFirstCommand` and runs the execution
in a new process at the priority of the calling process minus 1 (`debug` answers the process). Before its first command the execution
signals `GtPdfwCommandHalt` (a subclass of `Halt`, so that GT captures it when stepping). The halt is signalled by a method of
`GtPdfwExecution` (the policy only answers whether to halt), so that the context the debugger selects first (the halt's
`signalerContext`) has the execution as its receiver; the halt knows its execution. The standard GT debugger opens, with the real stack
and its Into, Over and Through. Next to the stack it shows the `<gtContextView>` views of the selected context's receiver
(`GtAbstractExpandableDebuggerElement>>collectContextDebuggingViewsIn:`): `GtPdfwExecution`'s views Next command, Page preview (the next
command highlighted), Content bytes (the last command's bytes highlighted) and Graphics state carry both `<gtView>` and
`<gtContextView>` (one method each, the views of §W13). The halt has `<gtStackAction>` methods of the form `gtXFor: anAction inContext:
aPhlowActionContext` (the session is `aPhlowActionContext currentDebuggingSession`), which the debugger adds to its main toolbar
(`collectTargetDebuggingActions`; e.g. `ConnectionTimedOut>>gtZincActionContinueWaitingFor:inContext:`). They call the halt's
`nextCommandIn: aDebugSession` and `endOfPageIn: aDebugSession`:
- **Next command**: repeat `aDebugSession stepOver:` on the execution's `step`/`run` context until the execution's `nextIndex` has
  increased, then let the debugger update (the sends run at full speed; exceptions are still captured);
- **End of page**: the same until a `GtPdfwEndPageCommand` has been executed.
Run is the debugger's Resume. The views and actions apply only to sessions on a `GtPdfwCommandHalt`; an error raised inside an execution
opens the ordinary debugger, where the context views still show the execution's state.

**Probe first (milestone W5.1).** Before building anything else in W5, check this design against the image's GT debugger: that
`<gtContextView>` views of a context's receiver show next to the stack, that `<gtStackAction>` methods of the halt appear, and that
repeated `stepOver:` reaches the next command and refreshes the views. If it cannot be built as described, stop and ask (§C0.3) with what
you found.

**Example without a window.** `anExecution runHalting` runs in the current process with the halt policy; the example catches the halt with
`on: GtPdfwCommandHalt do:`, builds a debug session for it (`GtDebugSession forExceptionFromExampleFor: aHalt`), checks that the
execution answers its `<gtContextView>` views and the halt its `<gtStackAction>` actions, sends `aHalt nextCommandIn: aSession` and
checks that `nextIndex` increased, then drops the session **without terminating it** (terminating a session made by
`forExceptionFromExampleFor:` runs the ensure blocks of the copied stack, which belong to the running example; see
`GtDebuggerSessionForTestsExamples>>testExplicitSessionTerminationNotNeeded`), and answers the execution.

### W10.6 What stays in memory while writing
Per document: the file writer's offsets, MD5s and kinds (§W4.3); page references; per font resource the codes (glyph, text, first command
index); image identities and form and ExtGState references; destinations (name → page reference, top) and the set of names links
referred to; outline items (title, destination name, level); page labels; problems (with origin summaries). Per open page: its content
bytes, resource names and link annotations. Per chapter being laid out: its blocks, figures and laid-out pages. Records belong to the
execution and only exist for recorded pages. Nothing else grows with the document. `aDocumentWriter retainedState` answers a
`GtPdfwRetainedState` with the count of each kind above.

### W10.7 Stepping a whole book
A book is stepped chapter by chapter: `GtPdfwPlayer on: (aFlowDocument chapterAt: n)` materializes that chapter alone (its figures are
built once), so stepping does not depend on the size of the book. To see how chapter n was written inside the real file, export with
`GtPdfwRecordPages pages: anInterval`: the result keeps those page records with the real bytes, codes and object numbers, and the
inspection (§W10.4) maps them into the real file. Phase W9 measures both (§W15.9).

