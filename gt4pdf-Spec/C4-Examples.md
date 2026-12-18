### C4.1 Classes and style
- Examples are in the examples package of their part; example classes (those with `<gtExample>` methods) subclass `Object`, helper
  classes of the examples package what their role needs; examples are instance methods with the `<gtExample>` pragma, in protocol
  `examples`.
- Every example **answers the object it built**, so it can be used in documentation and opened in the inspector. Assert facts with
  `self assert:` and `self assert: actual equals: expected`; compare floating-point values with a tolerance of 0.001.
- Build examples on each other: an example that needs an object another example builds calls that example.
- Name examples after what they show (e.g. `f2Document`, `helloWorldScript`, `shapesPageRecords`).
- An example that needs mutool asserts nothing about mutool's results when the mutool executable does not exist, and says so in what
  it answers.

### C4.2 Running them
Run examples **whenever you want, as often as you want** — while developing, not only at the end — with the MCP tools
`exampleMethodRun` (one example) and `examplesInClassesRun` (all examples of the given classes), or as the additional instructions
(§C0.4) say for the image you work in. Every MCP call must finish well under 40 s: split slow example classes and run slow examples one by one.

### C4.3 View examples are selective
Every view must be created as the part's document says, and **every `<gtView>` method must be exercised**, but not on every object.
`assertObjectPhlowViewsFor:` costs a noticeable time per object, so choose few:
1. the main objects of the part on every fixture or case the part names for them;
2. **one representative per class** that defines a `<gtView>` method, with real content; a second one only where a view behaves
   differently;
3. **null objects**: for each class whose views can meet a null object, one instance in that state;
4. a **coverage guard** per part (`viewClassesCovered`): it collects the part's classes that define `<gtView>` methods and asserts that
   each is represented in 2.; it answers the list of classes with the object used for each.

Group the checked objects into examples that each run well under 40 s (about 12 objects per example).

