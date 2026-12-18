The prompt to plan a PDF inspector and differ from scratch, without these instructions and without this repository. It gives the goal in general terms and asks for a plan, the first step towards detailed instructions like the ones in [Instructions](Instructions). It runs in a coding agent connected to a plain Glamorous Toolkit image through its MCP server. See [Preparing a run](Preparing-a-run) for what to set up, and copy the prompt before you start: the planning run needs nothing else from this repository.

```
You are planning a new Glamorous Toolkit tool: a PDF inspector and differ. Do not implement it. Your result is a plan from which
detailed implementation instructions can be written, phase by phase, for agents that will implement them later.

What we want
- A tool in Glamorous Toolkit (Pharo) that reads any PDF at the level of its file format: the bytes, the objects, cross-reference
  tables and streams, incremental updates, object streams, the page tree, resources, fonts, images, annotations and content
  streams. Every part can be explored in the inspector through views, down to a single operation of a content stream.
- The main use case is to diff two PDF documents fast and find what changed at the level of the PDF operations, and to describe
  for each changed operation what changed: a text changed or moved, an image or a transform replaced, a font or colour changed,
  only metadata touched. Typical inputs are two versions of one generated document, such as the expected and the actual output of
  a document-generation test. Fast means that two documents of a few hundred pages are opened and diffed without mutool in seconds.
- Whatever can be read from the bytes alone works without external tools, including the text of shown strings, decoded from the
  fonts (/ToUnicode and encodings). MuPDF's mutool, which ships with Glamorous Toolkit in the image's libraries-extra folder, is an
  optional backend for renderings, for linking the glyphs it renders to the operations that drew them (mutool does not link them
  itself) and for pixel differences. Expensive backend data is computed per page and only when needed. The mutool that comes with
  Glamorous Toolkit differs between platforms and releases, and its folder name need not match the version of the binary: the tool
  reads the version from the binary and keeps working on other versions, or says clearly what it cannot do.
- It never fails on a broken or unusual PDF: what it cannot understand becomes a finding that it reports. Encryption, form logic,
  signatures and JavaScript are out of scope beyond showing their structure and a finding.
- Its explanations work for people and for an LLM. That includes a compact textual description of the differences by page in which
  invisible differences show: exact characters, escaped when they are not plain ASCII, with their codes and fonts. A no-break space
  typed as an ordinary space, or a character the font cannot show, must be visible there.
- It shows its own cost: how large the object graph of a document, a page or a diff is and where the memory goes (the object model,
  rasters, data from the backend), with a fast estimate and a precise measurement on request.
- It comes with a documentation database (Lepiter) for people, and with showcases: pairs of realistic documents with typical
  differences (a signature image replaced, a typographic apostrophe, a lost no-break space, a typo fixed, figures changed, a paragraph
  pushed to the next page, a document re-saved compressed, a font subset changed, only metadata changed, ...), each documented with
  the views that explain it.
- It is verified with GT examples (<gtExample> methods) that can be run at any time.
- Code style: polymorphism instead of type checks, classes for variants, null objects instead of nil, comments only for intent.
  Nothing in it names or depends on a particular organisation, customer or person.

Samples to analyse
- Create your own: small hand-written PDFs that each isolate one rule (fixtures) and a generated corpus of realistic documents and
  diff pairs, written deterministically by scripts. Dump them with mutool to see what MuPDF sees.
- Sample folder: <folder with sample PDFs, or "none">. If there is one, analyse it with subagents, read-only: which writers produced
  the files, which PDF features and quirks they use, and which kinds of differences occur between the pairs. Never copy the samples,
  quote their text or name their origin in anything you write; generic facts about them (the features they use, the kinds of
  differences) may go into the plan. Reproduce what you learn with fresh, invented data. Samples are often few and from one writer:
  cover the rest of the format with invented fixtures.
- PDFs from the internet may be analysed the same way; never copy them either.
- Ship only fonts and data whose licence allows it. Glamorous Toolkit comes with SIL OFL fonts (Source Sans Pro, Source Code Pro) in
  its gt-extra folder; avoid tables with an unclear licence.
- Python (standard library) is only a tool to write and check the fixtures and the corpus: neither the tool nor its examples need it.

How to work
- The Glamorous Toolkit image is reached through the MCP tools of the server "<server name>". Explore it read-only: never compile,
  never create classes, never change Lepiter pages. Find what it offers for this tool: running external processes, the mutool
  executable and its JavaScript API, files, JSON, views (Phlow, Bloc), GT examples, diffing support, Lepiter.
- Use subagents for independent pieces of exploration (the image, mutool, the samples), each with a narrow brief.
- Write files only in <working folder>: the plan, and the scripts and PDFs you make while exploring.

The plan: <working folder>/PLAN.md
1. The goal and the main use cases in your own words, and what is out of scope.
2. The architecture: the layers (from the bytes to the object model, the optional backend layer, the content operations, the link
   between rendered glyphs and operations, the diff), the packages, and the main classes with their responsibilities.
3. The contract with mutool: how its data is extracted and stored, and what the tool does when mutool is not there.
4. The phases: each one a part that one agent can implement and verify on its own, with its milestones, the examples that prove it
   and what it depends on. Order them so that a diff without mutool is usable early.
5. Verification: the fixtures, the corpus, their expected facts, and reference scripts that compute those facts independently of
   the Smalltalk code.
6. The views of the main objects, and the descriptions of differences for people and for an LLM.
7. Risks, and open questions for the user, each with your recommendation.
8. How to turn this plan into detailed instructions: which documents, in which order, and how an orchestrating agent with one agent
   per phase would run them. There is one image, so the phase agents run one at a time and only the phase agent changes the image.
   The run continues on its own unless there is an open question or examples fail, and every agent records its decisions and its
   progress in files, so that the instructions can be refined after the run.
Keep the plan to the decisions that matter: it is not the specification yet. Your final message is a summary of the plan in at
most 30 lines, followed by the open questions.
```

