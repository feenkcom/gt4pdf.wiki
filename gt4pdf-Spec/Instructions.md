# GtPdfi — instructions for the implementing agent

You will build **GtPdfi**, a Glamorous Toolkit tool that inspects any PDF at the level of its file format and diffs two PDFs.
These instructions are the specification. They were written after a working prototype: every rule below was checked
against a generated corpus and 26 hand-made fixture PDFs. Follow them literally. Where they leave something open, they say so.

This document is Part A of the gt4pdf specification. Read `spec/COMMON.md` first: it holds the rules that Part A and Part B share, in the sections §C0–§C6 that this document refers to. Part B, the PDF writer, is specified in `spec/WRITER.md`; Part A does not depend on it.

[0. How to work](0-How-to-work)

[1. Rules for this work](1-Rules-for-this-work)

[2. What the tool is for (short background)](2-What-the-tool-is-for-short-background)

[3. Architecture](3-Architecture)

[4. The dump contract](4-The-dump-contract)

[5. Domain model (public classes)](5-Domain-model-public-classes)

[6. Byte scan rules (phase 1)](6-Byte-scan-rules-phase-1)

[7. Content, attribution and areas](7-Content-attribution-and-areas)

[8. Diff rules (phase 4)](8-Diff-rules-phase-4)

[9. Findings catalog](9-Findings-catalog)

[10. Views](10-Views)

[11. Examples](11-Examples)

[12. Phases](12-Phases)

[13. Out of scope](13-Out-of-scope)

[14. Operation types and typed changes (phase 5)](14-Operation-types-and-typed-changes-phase-5)

[15. Documentation database (phase 6)](15-Documentation-database-phase-6)

