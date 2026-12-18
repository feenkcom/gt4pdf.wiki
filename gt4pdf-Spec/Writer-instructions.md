# GtPdfw — instructions for the implementing agent (Part B: writing PDFs)

You will build **GtPdfw**, a PDF writer for Glamorous Toolkit whose every step can be seen, explained and replayed, and on top of it
an exporter of Lepiter pages and whole Lepiter databases as PDF books. This document specifies Part B of the gt4pdf repository. Part A,
GtPdfi, the PDF inspector, is specified in `spec/INSTRUCTIONS.md`; the rules both parts share are in `spec/COMMON.md`. Read `COMMON.md`
completely first, then this document completely. Part B uses Part A as its oracle (§W14.2); you read Part A's document only where a
section here points to it. Follow these instructions literally. Where they leave something open, they say so.

[W0. How to work](W0-How-to-work)

[W1. Rules for this work](W1-Rules-for-this-work)

[W2. What the writer is for (short background)](W2-What-the-writer-is-for-short-background)

[W3. Architecture](W3-Architecture)

[W4. Objects and the file writer (phase W1)](W4-Objects-and-the-file-writer-phase-W1)

[W5. Document objects (phases W1–W4)](W5-Document-objects-phases-W1-W4)

[W6. Commands, targets and execution (phases W2–W4)](W6-Commands-targets-and-execution-phases-W2-W4)

[W7. Fonts and text (phase W3)](W7-Fonts-and-text-phase-W3)

[W8. Layout and the flow API (phase W6)](W8-Layout-and-the-flow-API-phase-W6)

[W9. The two APIs at a glance](W9-The-two-APIs-at-a-glance)

[W10. Seeing how a PDF is written (phase W5)](W10-Seeing-how-a-PDF-is-written-phase-W5)

[W11. Lepiter export (phases W7, W8)](W11-Lepiter-export-phases-W7-W8)

[W12. Problems](W12-Problems)

[W13. Views](W13-Views)

[W14. Examples](W14-Examples)

[W15. Phases](W15-Phases)

[W16. Out of scope](W16-Out-of-scope)

[W17. Documentation (phase W10)](W17-Documentation-phase-W10)

