**Why.** This specification is written for the implementing agent. People who want to understand GtPdfi (what it shows, how it works,
why it is built this way) need a short documentation that shows real objects. In GT that is a Lepiter database: pages of text with
live views of the objects that the examples build.

**Starting point.** Phases 1–5 are implemented, the GtPdfi packages are loaded in the image, and every example passes. Read
`PROGRESS.md` and `DECISIONS.md` first. Phase 6 writes pages, not model code: the only code it adds is the showcase example class of
§15.5. Besides this document, read `fixtures/EXPECTED-FACTS.md` and the repository's `showcases/README.md`. Together with the code,
they are the sources of the pages.

### 15.1 Rules
§C5.1 applies. For GtPdfi: the pages say, for instance, that the corpus check "compares with facts produced by reference scripts" (rule
1); they are consistent with `fixtures/EXPECTED-FACTS.md` and `showcases/README.md` (rule 2); the start page names the specification in
`spec/`.

### 15.2 The database
§C5.2 applies: this phase creates the database `gt4pdf` in `lepiter-gt4pdf/` and registers it with the expression given there, sets its
table of contents to the start page, and runs `database monitor saveDelay: Duration zero` again after every `reload`.

### 15.3 Pages
The page tree, with exactly these titles:

- **gt4pdf**: the start page and table of contents
  - What gt4pdf shows
  - Getting started with gt4pdf
  - gt4pdf architecture
    - The file as written: byte scan
    - Filters, encoded images and block balance
    - The backend: dumps and mutool
    - Document structure
    - Content streams and operators
    - Rendering and attribution
    - Areas and point queries
    - Findings
    - Comparing two PDFs
      - Object diff
      - Content diff
      - Pixel diff
    - Operation types and change categories
  - Exploring with the views
  - Examples, fixtures and corpus
  - Design decisions
  - Showcases: its children are Showcases at a glance, then the 16 showcase pages (§15.5)

**Start page.** Two sentences (what the tool is, and where the specification is), then one text snippet per link (`[[Page title]]`),
nested as in the tree. Showcases at a glance and the showcase pages are nested under Showcases, in this order.

**Reading order.** Each page under gt4pdf architecture ends with a link to the next page in the tree's order. Operation types
and change categories, the last one, links back to gt4pdf architecture. Each of these pages also links to its showcase in the
table of §15.5, where it has one.

**Sizes.** Sizes are words of text. Neither live snippets nor snippets that hold only a link are counted.

**Live content.** The column suggests the objects and the views (their titles in §10 and §14) that suit each page. Use the examples
that answer them.

| Page | Content | Words | Live content (suggestion) |
|---|---|---|---|
| gt4pdf | what the tool is; where the specification is; the links | ≤ 80 | none |
| What gt4pdf shows | the four layers of a PDF in brief; what one can see for one PDF and for two | ≤ 350 | f2's document, Summary or Anatomy, expanded; f8's content diff, Side by side, expanded |
| Getting started with gt4pdf | see below | ≤ 300 | one Pharo snippet, see below |
| gt4pdf architecture | the file as written (the byte scan) and the file as the backend sees it (the dump), joined by `GtPdfiDocument`; what is derived; the diff on top; the three packages; the links to the pages below it | ≤ 450 | f2's document, Objects |
| The file as written: byte scan | the sequential scan and its segments, revisions, xref tables and streams, object streams; why the scan never fails | ≤ 400 | f3's scan, Revisions; f6's scan, its xref |
| Filters, encoded images and block balance | filter chains and predictors; damaged data and unsupported filters; image data kept encoded; per-kind block balance | ≤ 300 | a chain decoded to its text, expanded; a JPEG kept encoded, Image, expanded; the findings of damaged streams and the blocks and findings of interleaved and unbalanced content, collapsed |
| The backend: dumps and mutool | why there is a backend; the dump as a strict contract; the runner and its per-page fallback; the three backends | ≤ 400 | f2's dump, its pages; one rejected dump of §4.2 |
| Document structure | the effective object table; pages and inherited attributes; resources, fonts, XObjects, annotations and appearances | ≤ 400 | f5's document, Pages or Object tree; f5's annotation, its appearance |
| Content streams and operators | operations with byte ranges; operator families; blocks and form invocations; codespace; graphics state; the cross-check | ≤ 450 | f2's page content, Operations and Structure; the graphics state before a fill |
| Rendering and attribution | expected and actual units, their alignment, owners; unattributed and unrendered units; synthesized appearances | ≤ 400 | f2's rendering, Matched pairs |
| Areas and point queries | areas of units and owners; what is at a point, topmost first; the Rendered view | ≤ 300 | a point query on f2's text, its owners |
| Findings | what becomes a finding; severity, subject and byte range; where findings are shown | ≤ 250 | f4's document, Findings |
| Comparing two PDFs | the object diff, and per page a content diff and a pixel diff; noise rules; links to the three pages below it | ≤ 350 | f8's document diff, Summary and Pages |
| Object diff | walking both documents from the trailer by path; what is not compared; noise | ≤ 300 | the object diff of f2 and f3, its differences |
| Content diff | operation keys, top-level blocks; moved, changed, deleted and inserted; pairing by operator | ≤ 300 | f7's content diff, its block changes |
| Pixel diff | rasters, cells, comparing one cell pixel by pixel | ≤ 300 | f8's pixel diff, its cells (collapsed: it needs mutool) |
| Operation types and change categories | operation types; effect operations and effect areas; typed changes; categories; the layered pictures | ≤ 450 | f11's content diff, Change categories; the Move map of f11's changed `Td` |
| Exploring with the views | every object is inspectable; Source views highlight byte ranges; forwarded views; null objects say what is absent; a route from a document to one glyph | ≤ 350 | f2's document, Pages |
| Examples, fixtures and corpus | examples as checks and as documentation; one line per fixture; the filter examples that build their bytes themselves; the corpus check; running the examples | ≤ 350 | none: annotations only |
| Design decisions | 8–10 decisions, two sentences each with the reason, e.g. own parser and interpreter, the backend only extracts, a strict dump contract, two layers kept apart and joined, a scan that never fails, variants and absences as classes, examples instead of tests, a deterministic diff, noise as explicit rules | ≤ 450 | none |
| Showcases | what the pairs are (invented, realistic, not tests); content changes and technical changes; one nested link per pair, in two groups: content changes (01–09) and technical changes (10–16) | ≤ 300 | none |
| Showcases at a glance | one sentence on what the page shows; then, under the headings Content changes and Technical changes, one text snippet per pair: its link in bold and one sentence on what changed, with its most telling view nested under it | ≤ 450 | one expanded example snippet per pair (§15.5) |
| Showcase NN: Title (16 pages) | §15.5 | ≤ 220 each | §15.5 |

**Getting started with gt4pdf** has four parts:
- **loading**: one sentence that points to the repository's `README.md`, without repeating it;
- **mutool**: what it adds and what works without it; how it is found (`GtPdfiMutoolLocation executable`); and where it is expected: on Windows
  where GT distributions ship it (`FileLocator imageDirectory / 'libraries-extra' / 'mutool-1.24.2'`), elsewhere as `mutool` on the
  `PATH`. Do not show the found executable in a live
  snippet: it is a machine path;
- **the entry points of §3**, as inline `code` in the text;
- **one Pharo snippet** that opens a showcase PDF with `GtPdfiNoBackend new`
  (`GtPdfiFixtures specDirectory parent / 'showcases' / '04-typo-fix-a.pdf'`).

### 15.4 Snippets
§C5.3 applies, with these exceptions for GtPdfi: a showcase page's first example snippet is expanded, and all 16 snippets of
Showcases at a glance are expanded (the page says that opening it builds every pair); a Pharo snippet may be the last snippet of a
showcase page (§15.5), and Pharo snippets on showcase pages may be longer than three lines. The mutool examples of §C5.3 are those that
build a `GtPdfiMutoolBackend` (e.g. a pixel diff answers the null pixel diff without mutool).

### 15.5 Showcases
Each pair of `showcases/` has one page. It is titled `Showcase NN: Title` after the pair's heading in `showcases/README.md`, without
Markdown: e.g. `Showcase 02: Typographic apostrophe`, `Showcase 11: Kerning: Tj → TJ`. Write it in the page's own words (§15.1 rule 4),
in this order:
1. **What changed**: 2–4 sentences.
2. **Why it happens in practice**: one sentence. For 01–09, from the README's "Why it is realistic". For 10–16, the cause that the
   README's "What changed" names (a different tool, a library upgrade, another writer); add no other reason.
3. **Look at**: 2–4 live views of the pair, chosen among those the README names for it. Each has a one-line caption that says what
   GtPdfi shows in it. The first is expanded and the others are collapsed.
4. One sentence on what is seen without mutool.
5. `Explained in [[Page]].`: one link to the page of this table. No links to the previous or the next showcase.
6. **Build it yourself**: a heading, then a Pharo snippet that builds the two documents and their diff, so that the reader can run it:
   `folder` from `GtPdfiFixtures specDirectory parent / 'showcases'`, `backend` as `GtPdfiMutoolBackend rasterScale: 1`, `documentA`
   and `documentB` with `GtPdfiDocument file:backend:` on the pair's `-a.pdf` and `-b.pdf`, and `GtPdfiDocumentDiff from: documentA to:
   documentB` as the answer.

The pages of the table:

| Showcase | Page | Showcase | Page |
|---|---|---|---|
| 01 | Operation types and change categories | 09 | Content diff |
| 02 | Operation types and change categories | 10 | The file as written: byte scan |
| 03 | Operation types and change categories | 11 | Content streams and operators |
| 04 | Pixel diff | 12 | Document structure |
| 05 | Operation types and change categories | 13 | Operation types and change categories |
| 06 | Comparing two PDFs | 14 | Object diff |
| 07 | Content diff | 15 | Operation types and change categories |
| 08 | Operation types and change categories | 16 | Comparing two PDFs |

The architecture pages link back to one showcase each:

| Page | Showcase |
|---|---|
| The file as written: byte scan | 10 |
| Document structure | 12 |
| Content streams and operators | 11 |
| Rendering and attribution | 01 |
| Areas and point queries | 09 |
| Comparing two PDFs | 06 |
| Object diff | 14 |
| Content diff | 07 |
| Pixel diff | 04 |
| Operation types and change categories | 02 |

The backend, Filters, encoded images and block balance, and Findings pages link to no showcase.

**The examples.** The live views come from a new class `GtPdfiShowcaseExamples` in `GtPdfi-Examples`. All its examples are
`<gtExample>` and `<noTest>`, and assert nothing, because the showcases are not tests.
- **One example per pair**, named after the file stem without its number, in camel case (`signatureReplaced`, `typoFix`,
  `fontSubset`). It answers `GtPdfiDocumentDiff from:to:` of the pair's two PDFs in
  `GtPdfiFixtures specDirectory parent / 'showcases'`, built with `GtPdfiMutoolBackend rasterScale: 1`.
- **Deeper objects.** Where a live view of the page is on a deeper object (page 1's page diff, a category, one changed operation, one
  document), add one example per object, named `<pair><Object>` (e.g. `typographicApostrophePageDiff`,
  `typographicApostropheTextMoved`, `signatureReplacedDocumentA`). Each one answers the object from the pair's example. Add only those
  that the page's live views need.
- **Reaching them without class checks.** Reach a category by its name (category names are data, §14.6), and a changed operation as
  the first change of its category; never by class (§1).
- **Showcases at a glance** embeds one view per pair, with `previewHeight: 400`. For the content changes (01–09) it is the Side by
  side of page 1's page diff (`<pair>PageDiff`, `gtSideBySideFor:`). For the technical changes it is the view where the difference is
  easiest to see: 10 the document diff's Objects, 11 the page diff's Side by side (operations), 12 the Changed glyphs of a changed text
  operation, 13 the Operand differences of a moved text operation, 14 the document diff's Noise rules, 15 the page diff's Operation
  changes, 16 the page diff's Side by side.
- **No caching.** The examples rebuild the pair; only the first snippet of a page is expanded, so opening the page builds it once.
- **Without mutool**, the examples still answer a diff, with backend findings and without a pixel diff.
- The class adds no view, so the coverage guard of §11.3 is not affected.

### 15.6 Registration after loading
§C5.2 "Registration after loading" applies: the phase report gives `BaselineOfGt4PDF loadLepiter` as the expression for a reader.

### 15.7 Checks (milestone 6.6)
§C5.4 applies. For GtPdfi, check 8 compares with `spec/INSTRUCTIONS.md`, `spec/fixtures/EXPECTED-FACTS.md` and `showcases/README.md`
among the Markdown files; check 9's classes are those of the three packages of §3 or plain GT; check 10 covers every example of phases
1–5: run `examplesInClassesRun` on each fast example class separately, the corpus examples and the views examples one by one with
`exampleMethodRun`, leave out `GtPdfiShowcaseExamples`; additional instructions (§0.4) say whether their example classes count.

### 15.8 Order of work
Follow milestones 6.1–6.7 of §0.6:
- In 6.2, create every page with its title only, and the start page, so that every link resolves when it is written.
- Then write the pages in the order of §15.3.

Log in `DECISIONS.md` every page you added, merged or left out compared with §15.3. Also log every place where the code made you
describe something differently from this document.

