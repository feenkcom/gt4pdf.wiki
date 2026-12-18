§C1 applies. For GtPdfi:
- the class prefix is `GtPdfi`; the three packages of §3 use only classes and methods of plain GT and Pharo (and their own);
- the only allowed `perform:` is a conversion at a boundary: `GtPdfiDumpReader` mapping a JSON `kind` string to its check/convert method;
- absent concepts are the null objects that §5 names, or your `GtPdfiNo…`/`GtPdfiMissing…` helpers;
- where an order of strings is a fact (§4.2, §14.6), compare by code point explicitly;
- evaluations may create and delete files only in `FileLocator temp / 'gtpdfi'`; phase 6 is the documentation phase of §C1 (§15);
- run the examples with the MCP tools `exampleMethodRun` (one example) and `examplesInClassesRun` (all examples of the given classes),
  or as additional instructions (§0.4) say.

**Intended exceptions** to the conventions:
- inside `GtPdfiDumpReader` (and only there), the parsed JSON values are foreign objects (`Dictionary`, `Array`, `String`, `SmallInteger`,
  `Float`, `Boolean`, `nil` from `STONJSON`); the reader may check them with Pharo's existing testing messages (`isDictionary`,
  `isArray`, `isString`, `isInteger`, `isFloat`, `isNumber`, `isBoolean`, `isNil`) — conversion at the boundary. Do not add extension
  methods to these classes;
- `GtPdfiUnitKind` is a value object compared by equality (it is the alignment key of §7.5);
- `GtPdfiFixtures class>>specDirectory` answers the default when nothing was set (class-side configuration, §11.2);
- the memory walk (§7.9) is reflection by nature: `GtPdfiMemoryWalk` reads slots with `instVarAt:` and `basicAt:`, measures with
  `sizeInMemory`, leaves out classes and symbols with `isBehavior` and `isSymbol`, and decides which objects to enter by the name of
  their class's package and a fixed list of Pharo collection classes;
- the colour swatch (§14.4) checks the colour components of a `GtPdfiGraphicsState` with `isNumber`: they are numbers or, for pattern
  names, strings (D-019), and an invalid colour (wrong count, non-numbers) shows no swatch (D-045).

