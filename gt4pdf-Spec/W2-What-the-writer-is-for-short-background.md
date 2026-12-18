A PDF is written as numbered objects: dictionaries, arrays, streams. Pages point to content streams, which hold postfix drawing operators
(`q`, `cm`, `re`, `f`, `BT`, `Tf`, `Tj`, `Do`…), and to resources: fonts, images, forms and graphics states. At the end come the
cross-reference table, which gives the byte offset of every object, and the trailer (§C2).

The user must be able to see, for any PDF that GtPdfw writes:
- **before it is written**: the commands that will write it, at the level the author chose — a flow of chapters, headings and paragraphs,
  or drawing commands on pages — each one explorable;
- **while it is written**: execute the commands one by one in a player or in the debugger, and see after each one the page so far, the
  operators and bytes the command wrote, the objects written and the graphics state;
- **after it is written**: for every operator, the command that wrote it, and for every command, the block and the Lepiter snippet it came
  from; and the written file, opened in the inspector of Part A, with the same chain.

And the writer must scale: the whole Glamorous Toolkit Book (690 Lepiter pages, 12,074 snippets) is exported to one PDF without keeping
it in memory (§W10.6).

Verified facts this design rests on (measured in plain GT 1.1.725):
- GT ships Source Sans Pro (12 faces) and Source Code Pro (14 faces) as TrueType files (`glyf` outlines, units per em 1000, fsType 0, OFL
  licence), readable as bytes through `BrGlamorousFonts fontSpecifications` (`BrGlamorousFontSpecification>>familyName`, `weight`,
  `isItalic`, `bytes`).
- `ZLibWriteStream` writes zlib data (header `78 5E`, Adler-32), which `/FlateDecode` reads. `MD5 hashMessage:` is pure Smalltalk
  (about 4 MB/s).
- Bloc cannot export an element as vector PDF (`BlSpartaSkiaCanvasBuilder class>>pdf:extent:` is `shouldBeImplemented`), but it draws
  every element through the abstract Sparta canvas protocol, so a canvas of our own can record an element's drawing as commands
  (§W11.8); text elements reach it as glyph runs of the GT fonts, with the same glyph ids and advances as their files.
- Lepiter's export framework (`Lepiter-Export`) builds snippet elements and settles them with a `BlScripter`; `GtPharoStyler`
  highlights Pharo code headless (§W11).
- `mutool draw` of one page costs about 175 ms, mostly process start: fine for checking, too slow for live stepping. Live previews are
  drawn by GtPdfw itself (§W10.1); mutool is the independent check.

