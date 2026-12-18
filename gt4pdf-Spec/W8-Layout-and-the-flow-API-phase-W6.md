### W8.1 Styles
`GtPdfwStyle default` gives every number the layout uses, in points. It is a class with methods; a custom style is a subclass. All
layout arithmetic is exact: integers and Fractions (a decimal value of the tables below is the Fraction it denotes, e.g. 8.5 is 17/2;
widths are the whole thousandths of §W7.2 `× size / 1000`); Floats never enter the layout. Values:

| Element | Face, size | Line height | Space before / after | Other |
|---|---|---|---|---|
| body paragraph | sansRegular 10 | 14 | 0 / 6 | colour black |
| chapter title | sansBold 20 | 26 | 0 / 14 | first block of the chapter's first page |
| heading level 2 / 3 / 4–6 | sansBold 15 / 12.5 / 10.5 | 20 / 17 / 14 | 14 / 6, 12 / 4, 10 / 3 | |
| inline code | mono of the run's weight and style, 0.9 × the block's size | (the block's) | — | background gray 0.93 |
| code block | monoRegular 8.5 | 11 | 6 / 6 | background gray 0.95 over the available width; padding 4 on every side, so the text width is the available width − 8 |
| link text | (the run's face) | | | colour `Color r: 0 g: 0.33 b: 0.67`; a link that cannot be followed gray 0.4 (§W11.5) |
| list | (body) | | 0 / 6 | indent 14 per level; marker `•` (U+2022) or `n.`, in the body colour and in the item's first line's face and size, right-aligned 4 before the text |
| quote | sansItalic 10 | 14 | 0 / 6 | indent 12; bar 2 wide, gray 0.7, its left edge at the quote's left edge, over the quote's height on each page |
| table | sansRegular 9; header sansBold 9 | 12 | 6 / 6 | §W8.4 |
| figure | — | — | 6 / 6 | §W8.4 |
| caption | sansItalic 9 | 12 | 2 / 0 | its lines break at the available width and are centred; it starts 2 below the figure, and the figure's 6 after follows the caption |
| placeholder | sansItalic 9, text gray 0.4 | 12 | 6 / 6 | box over the available width, 0.5 wide gray 0.6, padding 6, text left-aligned |
| nesting | — | — | — | indent 12 per level, at most 5 levels |
| table of contents | sansRegular 10 | 14 | — | title "Contents" sansBold 20, line height 26, then 14 space |

`Color gray: g` gives gray `g`. **Faces within a block**: bold makes the block's face bold, italic makes it italic (bold italic in a bold
heading's italic run); a quote's bold run is sansBoldItalic; inline code uses mono with the run's style and weight: the mono family has two
weights, so a run of weight 600 or more is 700 and any other 400 (`GtPdfwStyle>>monoFaceOfWeight:italic:`).

### W8.2 Blocks and the flow builder (the flow-level fluent API)
Blocks: `GtPdfwParagraphBlock` (inline runs), `GtPdfwHeadingBlock` (level 2–6, inline runs), `GtPdfwCodeBlock` (lines, each an array of
inline runs), `GtPdfwListBlock` (kind `GtPdfwBulletListKind` or `GtPdfwNumberedListKind` with its start number, items of blocks),
`GtPdfwQuoteBlock` (blocks), `GtPdfwTableBlock` (an optional header row and rows; a cell is inline runs), `GtPdfwFigureBlock` (an image
or a form, its natural size in points, caption runs), `GtPdfwIndentBlock` (blocks, one nesting level), `GtPdfwPlaceholderBlock` (inline
runs), `GtPdfwPageBreakBlock`, `GtPdfwAnchorBlock` (destination name). Inline runs: `GtPdfwTextRun` (string, `GtPdfwInlineStyle`) and
`GtPdfwLinkRun` (runs, target). `GtPdfwInlineStyle` is a value: face, size, colour, background (`Color` or `GtPdfwNoBackground`). Every
block has an `origin` (§W6.7); its runs have none. `GtPdfwChapter`: title, level (1 by default), destination name, blocks, origin.

```pharo
document := GtPdfwFlowDocument new.
document title: 'A small book'.
document chapter: 'Getting started' do: [:flow |
	flow paragraph: [:p | p text: 'Open '; bold: 'Glamorous Toolkit'; text: ' and evaluate '; code: '3 + 4'; text: '.'].
	flow heading: 'Links' level: 2.
	flow paragraph: [:p | p link: 'the website' toUri: 'https://gtoolkit.com'; text: ' or '; link: 'the next chapter' toChapter: 2].
	flow code: 'a := 3 + 4.
a printString'.
	flow bulletList: [:list | list item: 'one'; item: 'two'; itemDo: [:item | item paragraph: [:p | p italic: 'three']]].
	flow table: [:table | table header: #('Name' 'Value'); row: #('a' '7')].
	flow figure: (GtPdfwRasterImage form: aForm) caption: 'A figure'.
	flow indented: [:inner | inner paragraph: [:p | p text: 'nested']]].
document chapter: 'Next' do: [:flow | flow paragraph: [:p | p italic: 'The end.']].
document pdfBytes
```

Paragraph builder: `text:`, `bold:`, `italic:`, `boldItalic:`, `code:`, `run:style:`, `link:toUri:`, `link:toDestination:`,
`link:toChapter:` (the chapter source's `destinationNameAt:`), `link:do:` (a link around the runs built in the block). Flow builder:
`paragraph:`, `heading:level:`, `headingDo:level:`, `code:` (a string, unstyled), `codeLines:` (an array of arrays of runs),
`bulletList:`, `numberedList:`, `numberedList:start:`, `quote:`, `table:`, `figure:caption:`, `figure:size:caption:`, `indented:`,
`placeholder:`, `pageBreak`, `anchor:`. List builder: `item:` (a string), `itemDo:` (a block receiving a flow builder). `chapter:do:`
evaluates its block at once: it is for documents that fit in memory; long documents give a chapter source (§W8.6).

### W8.3 Line breaking
- A paragraph's text is the concatenation of its runs. CR, LF and CR LF split it into **hard lines** (a line end at the very end of the
  paragraph adds no line; two line ends in a row make an empty line of the block's line height). Each hard line is cut into **pieces**
  after each space (U+0020; runs of several spaces stay in the piece before them); a piece may hold parts of several runs. A line takes
  pieces while their width, without the trailing spaces of the last piece, is ≤ the available width. A piece is too wide when its width
  without trailing spaces exceeds the available width: it starts a new line (unless the line holds nothing but leading spaces, then it
  continues that line) and is cut after the last character that fits (at least one
  character per line); the rest is a piece that starts the next line, which then takes further pieces as usual. Trailing spaces at a line
  end are not drawn and are not part of the line's text. A hard line keeps its leading spaces; a line that starts because the previous
  one was full drops them. No hyphenation, no justification.
- Tabs become one space in text and four in code. Other characters below U+0020 are dropped. A paragraph without text takes no space.
- Code block lines are never cut at spaces: a line wider than the block is cut after the last character that fits and continues on the
  next line, indented by the width of two spaces.
- A line's height is its block's line height (runs of another size do not change it). Its baseline is at `top + (height − maxSize) / 2
  + maxAscent` (the division first), where `maxSize` is the largest size on the line and `maxAscent` the largest `ascender × size / 1000` (the face's ascender in whole thousandths, §W7.2).
- A line gives, in this order: background fill commands (inline code: the fragment's width without trailing spaces × the line height),
  one text command per fragment (consecutive pieces of one run on the line), and one link command per contiguous link fragment (its width
  × the line height).

### W8.4 Pagination
- The **frame** is the page minus the margins; the **available width** is the frame width minus the indents in effect (nesting, lists,
  quotes, which add up).
- Blocks are placed top to bottom. Between two consecutive leaf blocks the gap is the largest of the space-after of every block ending
  there and the space-before of every block starting there; at the top of a frame there is no gap.
- A line fits when its bottom is at or above the frame bottom; spaces after need not fit.
- Lists, list items, quotes and indented blocks are containers, not units: their leaf blocks are placed one by one with their own rules.
  A list marker is drawn with its item's first line; a quote's bar spans the quote's part on each page.
- A paragraph splits between lines: as many lines as fit, keeping at least 2 lines on each side when it has 4 or more lines; with fewer,
  it moves whole to the next page unless it is at the top of a frame.
- A code block splits between any two lines; each part has its own background and padding, and a part fits when its last line plus the
  padding below it fits (at least one line per part).
- A heading stays with what follows: if the heading and the start of the next block do not fit, the heading moves to the next page,
  unless it is at the top of a frame. The start is: 2 lines of a paragraph (all its lines when it has fewer), of a list's first item or of
  a quote; padding plus 2 lines of a code block; the header and first row of a table; a whole figure with its caption or placeholder; for
  a heading, that heading and its own start; an anchor is skipped.
- A **table** takes the available width; its columns are equal (available width / column count); every cell edge is stroked 0.5 wide,
  gray 0.6, centred on the edge and not adding to sizes; cell text is left- and top-aligned inside a padding of 3; a row's height is its
  tallest cell (lines × 12 + 6); a missing cell is empty. A table splits between rows; each part holds the header row and at least one
  row; the header row is repeated at the top of each continuation. A table writes, row by row, its cell texts, then all its strokes. A row
  that does not fit in a frame (taller than it, or below a header that leaves no room for it) is placed alone and overflows, with the
  problem `GtPdfwOverfullBox`; a header taller than a frame overflows too, reported once.
- A **figure** has a natural size (an image: its pixel size × 0.75 points; a form: its bounds; a figure from an element: §W11.7) and is
  scaled down, never up, to at most the available width and 0.6 × the frame height, keeping its aspect ratio; it is centred; it and its
  caption never split and move together to the next page if they do not fit, unless at the top of a frame. A figure whose caption makes
  it taller than a frame overflows, with the problem `GtPdfwOverfullBox`.
- A **placeholder** never splits: it moves whole to the next page if it does not fit, unless at the top of a frame; one taller than a
  frame overflows, with the problem `GtPdfwOverfullBox`.
- A page break ends the page; with nothing placed on the page yet it does nothing.
- Every chapter starts a new page with its title. A chapter's destination top is the top of the frame of its first page; a heading's is
  the top of its first line; an anchor's is the page and top of the next block as placed (the frame top of the next page when nothing
  follows on its page).

### W8.5 Page templates
`GtPdfwPageTemplate a4`: A4, margins `566929/10000` on every side, so the frame is `4818898/10000` wide and `7285040/10000` high. Its `decorate:` answers
the decoration commands of a laid-out page, drawn before the content: a header with the chapter title (sansRegular 8.5, gray 0.4, cut to
the frame width after the last character that fits, with `…` (U+2026) when cut), left-aligned at the left margin, baseline at
`height − 34`, on every page of a chapter except its first; a footer with the page label (sansRegular 8.5, gray 0.4), centred, baseline
at 28. Table-of-contents pages have the footer only. `GtPdfwPageTemplate letter` is the same on Letter; `GtPdfwPlainTemplate` draws
nothing.

### W8.6 Flow documents stream chapter by chapter
`GtPdfwFlowDocument` has a style (default `GtPdfwStyle default`), a template (default `GtPdfwPageTemplate a4`), information, a
table-of-contents choice (§W8.7) and a chapter source:
`GtPdfwChapterSource` (abstract; `size`, `titleAt:`, `levelAt:` (default 1), `destinationNameAt:` (default `chapter-<index>`),
`chapterAt:` answering a newly built `GtPdfwChapter`). `GtPdfwListChapterSource` holds the chapters made with `chapter:do:`; the Lepiter
export has its own (§W11.2); `GtPdfwGeneratedChapterSource` (examples) generates chapters on demand.
`document commandSource` answers a new `GtPdfwLayoutCommandSource`: at the start the label, deferred-pages and information commands (§W8.7);
then it asks for chapter 1, lays it out into `GtPdfwLaidOutPage`s, answers their commands page by page (begin page, decorations, content,
end page; the outline and destination commands of the chapter and its headings at the place they belong), and builds chapter 2 only when
chapter 1's last command has been taken. It keeps no reference to a finished chapter, its blocks, laid-out pages or figures.
Each command source builds its chapters in a new run of the chapter source (`newRun`), which keeps what that build collects (for the
Lepiter export, a `GtPdfwLepiterChapterRun`: its problems, statistics and code appendix), so building a chapter never changes the
source; a source that keeps nothing between builds is its own run.
`document chapterAt: index` answers a flow document with that chapter alone (same style and template, no table of contents); links in
it to other chapters give `GtPdfwUndefinedDestination` problems, as expected.

### W8.7 Table of contents, outline and page labels
- With more than one chapter the document starts with a table of contents (`tableOfContents: false` turns it off). Its page count is
  computed before chapter 1 is laid out: with H the frame height and n the number of chapters, `e = ⌊H / 14⌋`, `e1 = ⌊(H − 40) / 14⌋`,
  `pages = 1 + ⌈max(0, n − e1) / e⌉` (A4: e = 52, e1 = 49). Each entry is one line: the title (sansRegular 10, indented 10 per level above
  1 (at most 6 levels), cut to fit with `…`), and the page label right-aligned at the frame's right edge with at least 12 between them;
  the whole line is a link to the chapter's destination. The deferred content (`GtPdfwTableOfContents`, an immutable value holding the
  chapters' titles, levels and destination names from the chapter source) gets each chapter's first page through the deferred context
  (`destinationPageIndexOf:`, `labelTextOfPageIndex:`, §W5.10). The table of contents has the template's page size.
- The document's commands start: `GtPdfwPageLabelCommand` (lower roman) · `GtPdfwDeferredPagesCommand` (the table of contents) ·
  `GtPdfwPageLabelCommand` (decimal) · `GtPdfwInformationCommand` (when the document has information) · chapter 1 … Without a table of
  contents there are no label commands (and so no `/PageLabels`), and the footer shows the page number.
- Destinations: a chapter's is its source's `destinationNameAt:`; every heading's (levels 2–6) is `<chapter destination>/<k>` for the
  k-th heading of the chapter.
- Outline: a chapter of level L is an item of level L; its headings of level 2 and 3 are items of level L + 1 and L + 2.

