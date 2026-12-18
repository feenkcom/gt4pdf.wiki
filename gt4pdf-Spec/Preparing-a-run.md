What to set up before one of the two runs that start from a prompt: generating GtPdfi from these instructions ([Agent prompts](Agent-prompts), first section), or planning it from scratch ([Planning prompt](Planning-prompt)).

## Both runs
- **A Glamorous Toolkit image**, a recent download. It brings mutool in its `libraries-extra` folder; check that the folder has `mutool-<version>/mutool(.exe)`. Run that mutool without arguments: its first line gives the real version, which can differ from the folder name and between platforms. These instructions were checked with mutool 1.25.0 and 1.28.6 (§4.3 item 15).
- **Its MCP server.** In a playground of the image evaluate `GtLOnDemandMcpServer uniqueInstanceOnPort: 9081`. Use another port if 9081 is taken, and evaluate it again after restarting the image.
- **An agent connected to it.** Any coding agent that can use an MCP server over HTTP and start subagents (one per phase, §C0.7). Add the server to the agent's MCP configuration with the URL `http://localhost:9081` and a name, for example `gt`, and check that the agent lists its tools, such as `smalltalkCodeEvaluation` and `exampleMethodRun`. That name is the `<server name>` of the prompts.
- **Time.** A run takes hours and many agents. Say in the prompt whether you are away: an unattended run records its questions and goes on.

## Generating GtPdfi from these instructions
- **The repository**, cloned at `<image directory>/pharo-local/iceberg/feenkcom/gt4pdf`, the folder that `GtPdfiFixtures` expects (§11.2). Clone it with Iceberg without loading its packages, or with git.
- **A clean start.** On a new branch of the clone, remove `src/GtPdfi-*`, `lepiter-gt4pdf/` and `implementation/`: the phase agents write the code into the image, the documentation database into `lepiter-gt4pdf/` (§15.2) and their two files into `implementation/` (§0.4). Keep `spec/` as it is; nothing writes there.
- **An image without GtPdfi.** Do not load the packages of the repository; the agents create them.
- **The prompt** of the first section of [Agent prompts](Agent-prompts), with the repository path, the server name, and whether you are away.
- **Afterwards**: commit the packages with Iceberg, and the Lepiter folder and `implementation/` with them.

## Planning from scratch
- **Nothing from this repository.** Copy the prompt of [Planning prompt](Planning-prompt) beforehand; the run does not need anything else.
- **A working folder**, empty, for example a new git repository. The plan (`PLAN.md`) and every script and PDF the agent makes go there. Start the agent in it, connected to the MCP server as above.
- **Python 3** on the `PATH`, for the scripts that generate fixtures and documents.
- **Samples, optional**: a folder of PDFs whose differences matter to you, ideally pairs of an expected and an actual document. Keep it outside the working folder. The agent only analyses it: it neither copies the files nor quotes them.
- **The prompt** of [Planning prompt](Planning-prompt), with the server name, the working folder and the sample folder (or `none`).
- **Afterwards**: review `PLAN.md` and its open questions. The detailed instructions are written from it in the next step.

## Generating GtPdfw (Part B) from the instructions
- **An image with GtPdfi loaded**: Part B uses Part A as its oracle. Load the project with Metacello (`BaselineOfGt4PDF`), from the repository cloned at `<image directory>/pharo-local/iceberg/feenkcom/gt4pdf`, the folder that `GtPdfiFixtures` expects.
- **Its MCP server and an agent connected to it**, as for both runs above.
- **A work folder** outside the repository, for the plain-GT checks (§W0.3, §C6): it holds a fresh GT download and the throw-away copies, scripts and logs of the phases.
- **The implementation folder** (`implementation-writer/` in the repository by default).
- **The prompt** of the Part B section of [Agent prompts](Agent-prompts), with the repository path, the server name, the two folders, and whether you are away.
- **Afterwards**: the phases save the packages into `src/` without committing; review them, then commit the packages, `spec/writer/` and the implementation folder, and in phase W10 the Lepiter folder.

