### W0.1 Scope and phases
Ten phases, W1 to W10 (§W15). Each phase is done by one agent, which stops and reports at the end of its phase (§C0.1, §C0.8). Phase W1
starts from the gt4pdf repository as it is: GtPdfi (Part A) is loaded, complete and unchanged by Part B; GtPdfw does not exist yet.

### W0.2 What is fixed and what you decide
Fixed (do not change, do not extend):
- the layers, packages, public classes and entry points of §W3;
- the serialization and writing-order rules of §W4 (they make the output deterministic; the facts assert them byte for byte);
- the command catalogue of §W6.2 and the bytes each command writes (§W6.4);
- the font rules of §W7; the layout rules and numbers of §W8; the Lepiter rules of §W11;
- the problems of §W12, the views of §W13, the examples and facts of §W14 and the facts files of `spec/writer/`.

You decide:
- method names and internal structure beyond the selectors named here;
- private helper classes, prefixed `GtPdfw` and listed in your phase report, including null objects (`GtPdfwNo…`);
- the visual details of views and tools, within §W13;
- the algorithms behind a rule, as long as the rule and its facts hold.

Record these decisions in the decision log (§C0.5), entries `W-001`, `W-002`, …

### W0.3 Files
| File | What it is | Normative? |
|---|---|---|
| `spec/COMMON.md`, `spec/WRITER.md` | the instructions | yes |
| `spec/INSTRUCTIONS.md` | Part A; read only the sections this document names | for the oracle's selectors |
| `spec/writer/EXPECTED-FACTS.md` | facts of phases W1–W6, computed before the implementation by `spec/writer/check/ref_writer.py` | yes |
| `spec/writer/check/ref_writer.py` | reference computation of those facts (Python 3 standard library) | no — read it when a rule is unclear; the prose wins, and then tell the user |
| `spec/writer/SPARTA-PROBE.md` | the Sparta selectors Bloc was seen to send while drawing book figures (§W11.8) | no — a starting point |

- The implementation folder of Part B is `implementation-writer/` in the repository, unless the message that hands you these
  instructions names another folder. It holds `DECISIONS.md` and `PROGRESS.md` (§C0.5, §C0.6).
- Phases W7 and later **add** sections to `spec/writer/EXPECTED-FACTS.md` for their own facts (§W14.3); they never change the sections of
  W1–W6. Each added fact is checked by an independent means named next to it (mutool `show`/`trace` output, a computation by hand from
  the rule, the GtPdfi inspector, or Python standard-library code added to `spec/writer/check/`). Python is run by you from your shell
  (`python -I`), never from the image; its output is quoted in the facts file.
- Examples build PDFs in memory (§W4.6). The only files examples and evaluations write are under `FileLocator temp / 'gtpdfw'`.
- **Packages in the repository.** At the end of phases W1, W3, W6 and W9 (milestones "plain GT check"), save the GtPdfw packages and
  `BaselineOfGt4PDF` into the repository's `src/` with Iceberg (write the Tonel files to the working copy; never commit, never push),
  then run the plain-GT check of §C6 headless. To write the files without a commit (probe it in W1.6; check with `git status` from the
  shell that only `src/` changed; log what you used):

```pharo
| repository |
repository := IceRepository registry detect: [:each | each name = 'gt4pdf'].
#('GtPdfw-Model' 'GtPdfw-Examples') do: [:each |
	(repository workingCopy includesPackageNamed: each) ifFalse: [repository workingCopy addPackageNamed: each]].
repository index updateDiskWorkingCopy: repository workingCopy diffToReferenceCommit
```

  Adding the GtPdfw packages to `BaselineOfGt4PDF` (§W3.2) is allowed: the phase that
  creates a package adds it. These are the only changes outside the GtPdfw packages that Part B makes.
- **Work folder.** The kickoff message names a work folder outside the repository (in it: the plain GT image of §C6, throw-away copies
  of images, headless scripts and their logs). Phases W1, W3, W6 and W9 may create, run and delete files there with their file tools and
  the shell; §C1's limit on files written by evaluations does not apply to it.
- `COMMON.md`, `INSTRUCTIONS.md` and `WRITER.md` are exported from the Lepiter database "gt4pdf Spec"; everything else under `spec/` is
  kept as files, and only `spec/writer/EXPECTED-FACTS.md` and `spec/writer/check/` are written by Part B agents, as said above.
- In phase W10 the Lepiter store writes the documentation pages into `lepiter-gt4pdf/` (§W17).

### W0.4 Milestones (one line each in the Milestones list of `PROGRESS.md`, §C0.6)

| Phase | Milestones |
|---|---|
| W1 | W1.1 Values and their serialization · W1.2 File writer: header, objects, streams, xref, trailer, `/ID`, modes · W1.3 Document writer, pages and page tree · W1.4 The oracle (checks 1, 2, 5) and the W1 facts pass · W1.5 W1 views · W1.6 Plain GT check · W1.7 Phase report |
| W2 | W2.1 Geometry, colours, alpha, paths · W2.2 Content commands, scripts, page builder, page sources · W2.3 PDF target and state tracker · W2.4 Links and destinations · W2.5 Execution, recording, provenance; oracle check 3 · W2.6 W2 views and facts · W2.7 Phase report |
| W3 | W3.1 TrueType reading · W3.2 GT faces · W3.3 Glyph runs and text commands · W3.4 Font resources, codes, subsets · W3.5 Type0 objects and ToUnicode; oracle check 4 · W3.6 Outlines · W3.7 W3 views and facts · W3.8 Plain GT check · W3.9 Phase report |
| W4 | W4.1 Images · W4.2 Form XObjects · W4.3 Outline, page labels, information · W4.4 Deferred pages · W4.5 W4 views and facts · W4.6 Phase report |
| W5 | W5.1 Debugger probe (§W10.5; stop and ask if it fails) · W5.2 Preview · W5.3 PDF of the current page · W5.4 Command player · W5.5 Inspector link · W5.6 Debugger views and actions · W5.7 Preview views of W2–W4 classes, W5 views and examples · W5.8 Phase report |
| W6 | W6.1 Styles and inline runs · W6.2 Blocks and the flow builder · W6.3 Line breaking · W6.4 Pagination and page templates · W6.5 Table of contents, outline and labels · W6.6 Chapter sources and streaming · W6.7 W6 views and facts · W6.8 Plain GT check · W6.9 Phase report |
| W7 | W7.1 Chapters and their order · W7.2 Text snippets into blocks · W7.3 Annotations, labels, links, code appendix · W7.4 Code snippets and highlighting · W7.5 Raster figures and the figure cache · W7.6 The other snippets, nesting, problems · W7.7 Export result and views · W7.8 W7 examples and facts · W7.9 Phase report |
| W8 | W8.1 Sparta probe · W8.2 Recording canvas: transforms, clips, fills, strokes, alpha, images · W8.3 Text runs as text commands · W8.4 Raster fallback · W8.5 W8 views and examples · W8.6 Phase report |
| W9 | W9.1 GT book exported headless with the oracle passing · W9.2 Measurements · W9.3 Stepping a book chapter and recorded pages · W9.4 Plain GT check · W9.5 Phase report |
| W10 | W10.1 Pages created and linked · W10.2 Pages written · W10.3 Checks of §C5.4 pass · W10.4 Phase report |

