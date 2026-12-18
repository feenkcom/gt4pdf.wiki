**An own parser and interpreter.** gt4pdf parses objects and content streams itself instead of using a PDF library. Only a parser of its own can keep the byte range of every value and operation, which the Source views and the findings need.

**The backend only extracts.** mutool is asked for facts: objects, drawing events and rasters, nothing it would have to interpret. Its JavaScript engine is too limited for heavy work, and interpretation written in Smalltalk can be inspected and checked like the rest of the model.

**A strict dump contract.** A dump follows a schema, and the reader rejects any deviation at the path of the first wrong value. A dump read halfway would give plausible but wrong answers; a rejected one gives a document built from the scan and a finding.

**Two layers, kept apart and joined.** The scan and the dump stay separate objects, and the document joins them only in its effective object table. A disagreement between what is written and what the renderer sees therefore remains visible as a finding instead of being merged away.

**A scan that never fails.** Whatever the scan cannot recognise becomes a segment and a finding, and the walk continues. The files most worth inspecting are the damaged ones.

**Variants and absences as classes.** Operators, operation types, events, findings, severities and changes are class hierarchies, and an absent value is a null object, never nil. Behaviour is chosen by polymorphism, so each view can rely on the protocol of what it shows and never breaks on a missing part.

**Examples instead of tests.** Every check is a GT example that answers the object it built. The checks thereby double as the live objects of the inspector and of these pages.

**A deterministic diff.** The diffs use the Myers algorithm with a fixed tie-break, and pair operations by operator only, without heuristics. The same pair always gives the same answer, so it can be compared with facts computed independently.

**Noise as explicit rules.** What counts as noise is a list of rule objects that a diff holds and shows. Hiding a difference is thus a visible choice, undone by making the diff with fewer rules.

**Categories named after types.** A changed operation is described by its type and the kind of change, such as text moved or colour changed. A reader then sees what happened on the page before looking at operators and operands.

