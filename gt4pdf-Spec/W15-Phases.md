### W15.1 Phase W1 — objects and the file writer
§W4, §W5.1–5.2, `GtPdfwRetainedState`, their views, the oracle with checks 1, 2 and 5, the W1 facts, the plain GT check.

### W15.2 Phase W2 — commands, targets, execution
§W5.3, §W5.6, §W6 except the text, image, form, outline, label, information and deferred-pages commands and their builder messages;
recording and records; problems (§W12, the classes and the writer's collection); oracle check 3; their views and facts.

### W15.3 Phase W3 — fonts and text
§W7, text commands and builder messages, oracle check 4, views and facts, the plain GT check.

### W15.4 Phase W4 — images, forms and navigation
§W5.4, §W5.5, §W5.7–5.10, their commands and builder messages, form records, views and facts.

### W15.5 Phase W5 — seeing how a PDF is written
§W10.1–10.6, the Preview views of §W13, the W5 examples. Starts with the debugger probe (milestone W5.1).

### W15.6 Phase W6 — layout and flow documents
§W8, §W9, their views and facts, the plain GT check.

### W15.7 Phase W7 — Lepiter export with raster figures
§W11 except §W11.8, §W12's Lepiter problems, the fixtures, the W7 views and facts.

### W15.8 Phase W8 — vector figures
§W11.8 and the W8 examples; raster figures stay the fallback.

### W15.9 Phase W9 — the Glamorous Toolkit Book and plain GT
1. Save the packages into the repository (§W0.3). In a **throw-away copy** of a plain GT image with gt4pdf loaded as §C6 says (item
   5's load), headless (§C6 scripts), export the Glamorous Toolkit
   Book: `GtPdfwLepiterExport database: (LeDatabasesRegistry defaultLogicalDatabase databaseNamed: 'Glamorous Toolkit Book')` with vector
   figures, a figure cache in `FileLocator temp / 'gtpdfw' / 'figures'`, `publicBaseUrl: 'https://book.gtoolkit.com/'`,
   `measuringMemory: true`, `figureLog:` a file in the work folder, to `FileLocator temp / 'gtpdfw' / 'gt-book.pdf'`; the script writes
   the result summary to `FileLocator temp / 'gtpdfw' / 'gt-book-summary.txt'`. When the image dies, the last logged line names the
   snippet (and example): add it to `skippedSnippets` (or the example to `skippedExamples`), log it in the decision log, and run again. Start with `skippedExamples:
   #('PatternScripterExamples>>moldableDataWrapperWrappedGitHubOrganizationDataScript')`. These settings are the class-side method
   `GtPdfwLepiterExport class>>gtBook` (answers the configured export, runs nothing); the script sends it `exportTo:`.
2. The oracle on the book file: checks 1 and 2 on the whole document (`GtPdfiNoBackend`); checks 3 and 4 on 10 recorded pages in the
   middle (`(n // 2 - 4) to: (n // 2 + 5)`, an export with `GtPdfwRecordPages`); check 5 on those pages only
   (`checkWithMutool:pages:`); in the same headless copy. If the mutool backend cannot read the book file in reasonable time, log it and
   run check 5 on the PDF of those pages alone.
3. Measurements, from the result (§W11.9): total time, time of the figures, PDF size, pages, figures by kind, problems by kind, the retained
   state at the end, and memory: after `Smalltalk garbageCollect`, `Smalltalk vm` old-space size and free old space before the export,
   after each chapter (the chapter source records them; report the largest, with its chapter) and after it; then the same export again with
   the filled cache. One milestone line in `PROGRESS.md` with the key numbers; the full list in the phase report.
4. Stepping: the player on the book chapter with the most PDF pages (from item 1's result), with the cache: time to the first step, the mean
   time per step over the first 100 steps, the time of one `stepBack` after 100 steps; and the inspection of the 10 recorded pages of item 2.
   In the development image, any long run is forked at priority 20 (below the MCP server's request processes) and yields between figures.
5. **Plain GT**: in a fresh plain Glamorous Toolkit image (the kickoff message names its folder), §C6: load, run every example of both parts
   with and without mutool, and repeat items 1 and 2 there. The phase is complete only when they pass there.

### W15.10 Phase W10 — documentation
§W17, after W9.

### W15.11 Phase report
§C0.8, for every phase; W9's report has the measurements of §W15.9 item 3 and 4.

