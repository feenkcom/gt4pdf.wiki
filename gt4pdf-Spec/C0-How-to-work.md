### C0.1 Phases
Each part is divided into phases, listed in its document. **Each phase is done by one agent, which stops and reports at the end of
its phase** (§C0.8); the orchestrator then starts the next one (§C0.7). A phase agent may also start in the middle of a phase,
continuing earlier work: then it reads the progress file and the decision log of its part (§C0.5, §C0.6) and the existing code first,
and picks up at the first milestone not yet reached.

### C0.2 What is fixed and what you decide
Each part's document lists what it fixes (formats, public classes, rules, facts, views, examples) and what it leaves to you. Record
the decisions you make in those areas, and your interpretations of unclear rules, in the decision log (§C0.5).

### C0.3 When to stop and ask
Stop and ask the user, instead of choosing yourself, when:
- a rule seems wrong, or contradicts another rule or a fact of your part's facts files or of the facts files of additional
  instructions (§C0.4);
- a format cannot express something you need;
- you would need a public class your part does not name, a new external dependency, or a change outside the packages of your part;
- the tools to run examples (§C4.2) are not available to you;
- a fact does not hold and you cannot find the cause in your own code within a reasonable effort.

Never "fix" a fact, a schema or a facts file to make your code pass.

**Unattended runs.** When the kickoff message says the user is away, you cannot ask. Then, instead of stopping: record the question as
a `question` entry in the decision log with the option you take and why, mark it under "Blocked / waiting" in the progress file, and
continue with the option that stays closest to the instructions — never changing the design, a format or a fact. If a question blocks
everything that remains, finish what you can and report. The user reviews those entries afterwards.

### C0.4 Files
Each part's document lists its files in `spec/`, which are normative where it says so. `COMMON.md`, `INSTRUCTIONS.md` and `WRITER.md` are
exported from the Lepiter database "gt4pdf Spec" (one page exports all three); the other files of `spec/` are kept as files. Do not
modify anything in `spec/` except what your part's document allows explicitly. Each part has its own **implementation folder**, named in its document unless the message that
hands you the instructions names another one; it holds that part's decision log and progress file. Write them with your file tools
(Write/Edit), not through the image.

**Additional instructions.** The message that hands you the instructions may name an additional instructions file for the image you
work in. Read it right after your part's document. It may add rules of the image, a package that extends your part, more facts and
more examples; it changes a rule only where it says so explicitly. Without such a file, the instructions are complete.

### C0.5 Decision log
Maintain `DECISIONS.md` in your part's implementation folder. It records the important decisions of the implementation so that the
user can refine the instructions for later runs. It is read by people and by the next agent, so keep entries short and factual.

**File rules**
- Create the file (and the folder) if it does not exist.
- Append only: never delete or rewrite earlier entries, also not those of earlier runs. If a decision replaces an earlier one, add a new
  entry that says `Supersedes D-007` (or `W-007`) and why.
- Each phase agent starts its work with a heading `# Run <date> — phase <N>`. Entry numbers continue across phases, agents and runs,
  with the prefix of the part: `D-001`, … in Part A, `W-001`, … in Part B.

**When**: write the entry when you make the decision, before or together with the code that depends on it — not only at the end of the
phase. Before the phase report, check that every decision of the phase is logged.

**What to log** (always):
1. **Interpretation** — a rule you found unclear, or that could reasonably be read another way, and how you read it.
2. **Choice** — a decision in an area left to you that shapes more than one method: a private helper class, a data representation,
   an algorithm, a performance trade-off, how a view is organised.
3. **Question** — every §C0.3 stop: your question, the user's answer, and what you did. (The log does not replace §C0.3: a deviation
   from the instructions still needs the user's answer first.)
4. **Discovery** — something about the environment that the instructions do not say or get wrong: an image API that behaves
   differently, a tool behaviour, a PDF case no rule covers, a fact that only held after unexpected work.
5. **Deviation** — anything the user allowed you to do differently from the instructions.

Do not log method names, routine refactorings, or decisions the instructions already make.

**Entry format** (Markdown, exactly these fields; omit a field only where marked optional):
```
## W-012 — Font codes assigned per (glyph, text) pair
- Phase: W3 · Date: 2026-12-10 · Kind: interpretation | choice | question | discovery | deviation
- Sections: §W7.4; EXPECTED-FACTS W3
- Context: what made a decision necessary (1–3 sentences).
- Decision: what you did.
- Alternatives: what else was possible and why you did not take it. (optional for discoveries)
- Evidence: the example, fact or Class>>method that shows it. (optional)
- Suggested change to the instructions: concrete wording to add or change, or "none".
```

### C0.6 Progress file
Maintain `PROGRESS.md` in your part's implementation folder: a brief status that the user can read at any time. Update it **after
every milestone** of your part's milestone table (and when you stop to ask, §C0.3).

**Format** (Markdown, keep the whole file short — a status, not a diary):
```
# <part prefix> progress

## Current status            ← replace this section on every update
- Updated: 2026-12-10 14:20 · Phase W3 · Last milestone: W3.3 Glyph runs and text commands
- Examples: GtPdfwFontExamples 14/14 passed; GtPdfwTextExamples not started
- Next: W3.4 Font resources, codes and subsets
- Blocked / waiting for the user: none (or the open question, with its decision-log number)

## Milestones                ← append one line per milestone reached, never edit earlier lines
- 2026-12-10 11:05 · W3.1 TrueType reading — 6 classes; GtPdfwFontExamples 9/9
```
If a milestone cannot be reached as described (e.g. examples still fail), record it as reached only when it is; otherwise put the
reason under "Blocked / waiting" in the current status.

### C0.7 Agents
The agent that the user hands the instructions to is the **orchestrator**. It implements nothing itself: it runs the phases
of one part in order, each in one new subagent, the **phase agent**.
- **Before a phase**, the orchestrator reads the part's `PROGRESS.md`. It skips a phase whose phase-report milestone is recorded, and
  starts the agent of the first phase that is not complete; that agent continues where the earlier work stopped (§C0.1).
- **The prompt of a phase agent** says which part and phase to implement and gives: the paths of `COMMON.md`, of the part's document,
  of the `spec/` folder and of the implementation folder; the additional instructions file, if any (§C0.4); that the user approved the
  design (§C1, Approval) and whether the user is away (§C0.3); and the phase reports of the earlier phases (§C0.8), as their agents gave
  them. It tells the agent to read `COMMON.md` and its part's document completely before it starts. It does not repeat, summarise or
  change the rules.
- **A phase agent** implements its phase only. While it runs, it alone changes the image, the decision log and the progress file: the
  orchestrator never runs two phase agents at the same time. A phase agent may start subagents of its own for read-only work (exploring
  the image, reading reference scripts, checking a fact); they compile nothing, run no examples and write no files.
- **After a phase report**, the orchestrator checks it against `PROGRESS.md` and continues with the next phase without asking, unless the
  report has an open question that needs the user's answer (§C0.3), examples of this or an earlier phase fail (§C0.8 says which), the
  report lists a deviation from the instructions, or the phase-report milestone is not recorded. Then it stops and reports to the user:
  the phase report and what it is waiting for. In an unattended run the recorded `question` entries do not stop it; it lists them at
  the end.
- **A correction** to a phase that has reported is made by a new agent for that phase, with the problem in its prompt. The orchestrator
  sends no further messages to a phase agent that has finished.
- **The final message** of the orchestrator, after the last phase or when it stops: one line per phase (the milestones reached and the
  example counts), the open questions, and the decision-log entries that suggest a change to the instructions.

### C0.8 Phase report (when you stop)
List: classes created (public and private helpers), the result of running all examples of your part — for Part B also those of
Part A, which it uses as its oracle — (passed/failed, failing examples with reasons), any deviation from the instructions and why, and open questions. Then list the decision-log entries added in
this phase (number and title), and separately those with a suggested change to the instructions. Update `PROGRESS.md` with the
phase-report milestone before you send the report. Do not start the next phase: the orchestrator does (§C0.7). The report goes in your
final message, which is what the orchestrator receives; keep it to about 40 lines.

