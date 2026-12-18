Prompts used to start agents on this specification. Replace the parts in angle brackets. Things that depend on the image, such as an additional instructions file or the implementation folder, belong in the prompt, not in the specification.

## Generating GtPdfi from the instructions
The prompt to give the orchestrating agent to run the whole generation, phases 1 to 7, with one agent per phase. See [Preparing a run](Preparing-a-run) first.

```
You are the orchestrator of the GtPdfi implementation.
- Read <repository>/spec/COMMON.md and <repository>/spec/INSTRUCTIONS.md completely, then run the phases 1 to 7 of INSTRUCTIONS.md as COMMON.md section C0.7 describes: one new subagent per
  phase, in order, each started when the previous one has reported. Implement nothing yourself, and keep your own work small: read
  PROGRESS.md and the phase reports, not the image or the code.
- The Glamorous Toolkit image is reached through the MCP tools of the server "<server name>". Tell every phase agent to use those
  tools directly.
- The implementation folder (INSTRUCTIONS.md section 0.4) is <repository>/implementation. <Additional instructions: <file>; pass them on (C0.4).>
- Approval: I approve the design of these instructions as written, for every phase. That covers compiling code that implements
  it, running the GtPdfi examples whenever needed and, in phase 6, creating, registering and filling the documentation database.
  Pass this approval on to every phase agent.
- <I am away: run unattended, as section C0.3 describes.> or <I am here: stop and ask as sections C0.3 and C0.7 describe.>
- Give each phase agent the prompt of section C0.7, with the reports of the earlier phases. Your final message is the one C0.7 describes.
```

## Implementing a phase
The prompt of one phase agent. The orchestrator writes it as section 0.7 says; it can also start one phase by hand.

You are the implementing agent for phase &lt;N&gt; of GtPdfi.
- Read `spec/COMMON.md` and `spec/INSTRUCTIONS.md` of the gt4pdf repository completely; §12 names the sections of phase &lt;N&gt;. &lt;Read the additional instructions `<file>` right after it (§0.4).>
- The implementation folder (§0.4) is `<folder>`. Read `DECISIONS.md` and `PROGRESS.md` there first. Your heading is `# Run <date> — phase <N>`, and your entries continue at `D-<next number>`.
- The image is reached through the MCP tools of the server `<server name>`; use them directly.
- Approval: the user approves the design of phase &lt;N&gt; as written. That covers compiling code that implements it and running the GtPdfi examples whenever you want.
- &lt;The user is away: work unattended, as §0.3 describes.>
- The reports of the earlier phases: &lt;reports&gt;.
- Start subagents only for read-only work (§0.7). Write your two files with your file tools.
- Your final message is the phase report of §C0.8, compact: at most about 40 lines.

## Reviewing the instructions for clarity
You are a fresh reviewer. Imagine you are the agent that will implement &lt;the phase or sections&gt; of the GtPdfi specification, `spec/INSTRUCTIONS.md` in the gt4pdf repository. Read it as that agent would, and report everything that would confuse you, block you or let you go wrong. Do not implement anything.
- Read `spec/COMMON.md`, §0, §1, §3 and &lt;the sections under review&gt;; skim the rest.
- Check every API that these sections name against the image, read-only.
- Classify each remark: **blocking** (an agent could not proceed or would surely go wrong), **divergence** (two agents would do different things) or **minor**. For each one, give the section, the problem, the evidence and a concrete wording. Say which remarks need a decision by the user rather than a wording fix.
- Read-only: never compile, never change files or Lepiter pages, never commit.
- Write the report to `<file>`. Your final answer is at most about 25 lines.

## Checking a phase against the rules
Check the GtPdfi code written in phase &lt;N&gt; against §C1, §C3 of `spec/COMMON.md` and §1, §10 of `spec/INSTRUCTIONS.md`: no `instVarNamed:`, `respondsTo:`, `isKindOf:` or `class =` checks, no `perform:` outside the allowed boundary, null objects instead of `nil`, and forward views only. Search the code itself rather than relying on the phase report. Read-only; report each violation with its method.

## Generating GtPdfw from the instructions
The prompt to give the orchestrating agent to run the whole generation of Part B, phases W1 to W10, with one agent per phase. See [Preparing a run](Preparing-a-run) first.

```
You are the orchestrator of the GtPdfw implementation (Part B of gt4pdf).
- Read <repository>/spec/COMMON.md and <repository>/spec/WRITER.md completely, then run the phases W1 to W10 of WRITER.md as
  COMMON.md section C0.7 describes: one new subagent per phase, in order, each started when the previous one has reported. Implement
  nothing yourself, and keep your own work small: read PROGRESS.md and the phase reports, not the image or the code.
- The Glamorous Toolkit image is reached through the MCP tools of the server "<server name>". Tell every phase agent to use those
  tools directly.
- The implementation folder (WRITER.md section W0.3) is <folder>; the work folder (W0.3) is <work folder>. <Additional instructions:
  <file>; pass them on (C0.4).>
- Approval: I approve the design of these instructions as written, for every phase. That covers compiling code that implements it,
  running the GtPdfw and GtPdfi examples whenever needed, saving the packages into src/ without committing and the plain-GT checks in
  the work folder (W0.3), and, in phase W10, adding pages to the documentation database. Pass this approval on to every phase agent.
- <I am away: run unattended, as section C0.3 describes.> or <I am here: stop and ask as sections C0.3 and C0.7 describe.>
- Give each phase agent the prompt of section C0.7, with the reports of the earlier phases. Your final message is the one C0.7 describes.
```

## Implementing a phase of GtPdfw
The prompt of one Part B phase agent. The orchestrator writes it as COMMON.md §C0.7 says; it can also start one phase by hand.

You are the implementing agent for phase &lt;W-number&gt; of GtPdfw.
- Read `spec/COMMON.md` and `spec/WRITER.md` of the gt4pdf repository completely; §W15 names the sections of your phase. &lt;Read the additional instructions `<file>` right after them (§C0.4).>
- The implementation folder (§W0.3) is `<folder>`, the work folder `<work folder>`. Read `DECISIONS.md` and `PROGRESS.md` there first. Your heading is `# Run <date> — phase <W-number>`, and your entries continue at `W-<next number>`.
- The image is reached through the MCP tools of the server `<server name>`; use them directly.
- Approval: the user approves the design of phase &lt;W-number&gt; as written. That covers compiling code that implements it, running the examples whenever you want, and what §W0.3 allows outside the image.
- &lt;The user is away: work unattended, as §C0.3 describes.>
- The reports of the earlier phases: &lt;reports&gt;.
- Start subagents only for read-only work (§C0.7). Write your two files with your file tools.
- Your final message is the phase report of §C0.8, compact: at most about 40 lines.

## Reviewing the writer instructions for clarity
You are a fresh reviewer. Imagine you are the agent that will implement &lt;the phase or sections&gt; of the GtPdfw specification, `spec/WRITER.md` with `spec/COMMON.md` in the gt4pdf repository. Read them as that agent would, and report everything that would confuse you, block you or let you go wrong. Do not implement anything.
- Read `spec/COMMON.md`, §W0, §W1, §W3 and &lt;the sections under review&gt;; skim the rest.
- Check every API that these sections name against the image, read-only; recompute a fact of `spec/writer/EXPECTED-FACTS.md` that the sections assert when in doubt (`spec/writer/check/ref_writer.py`).
- Classify each remark: **blocking**, **divergence** or **minor**, with the section, the problem, the evidence and a concrete wording. Say which remarks need a decision by the user.
- Read-only: never compile, never change files or Lepiter pages, never commit.
- Write the report to `<file>`. Your final answer is at most about 25 lines.

