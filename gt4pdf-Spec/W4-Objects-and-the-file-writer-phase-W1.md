### W4.1 Values and objects
Abstract `GtPdfwValue`; concrete: `GtPdfwNull` (`GtPdfwNull value`), `GtPdfwBoolean` (`GtPdfwBoolean true`, `false`), `GtPdfwInteger`,
`GtPdfwReal`, `GtPdfwName`, `GtPdfwLiteralString`, `GtPdfwHexString`, `GtPdfwArray`, `GtPdfwDictionary`, `GtPdfwReference`. Also
`GtPdfwStream` (a dictionary and its data; only ever the value of an indirect object) and `GtPdfwIndirectObject` (a reference and a
value). Each value answers `pdfBytes` (a `ByteArray`) and writes itself with `writeOn: aGtPdfwByteSink`. Values are immutable except
`GtPdfwArray` and `GtPdfwDictionary`, which are filled while an object is built; writing marks them written, and a later change raises
`GtPdfwWriterError`.

### W4.2 Serialization rules (exact; the facts assert them byte for byte)
1. **Integers**: decimal, `-` for negatives.
2. **Reals** (`GtPdfwReal value: aNumber`): `n := (aNumber * 10000) rounded`, computed on the exact value (a `Float` is first converted
   with `asTrueFraction`; NaN and infinities raise `GtPdfwWriterError`); `rounded` rounds half away from zero. A `Float` may be computed in Float arithmetic when that gives the same `n`: the exact computation is needed only when the product lies within rounding error of a half, or is too large for that error to be bounded. If `n = 0`, write `0`.
   Otherwise write `-` when `n < 0`, then `n abs // 10000`, and when `n abs \\ 10000 ~= 0`, `.` and that remainder as four digits
   zero-padded on the left, with trailing zeros removed. Examples: `0.5` → `0.5`, `1/3` → `0.3333`, `2/3` → `0.6667`, `0.05` → `0.05`,
   `-0.5` → `-0.5`, `-0.00004` → `0`, `-0.00005` → `-0.0001`, `12.0` → `12`, `-1.25` → `-1.25`. A decimal literal such as `0.00015` is a
   `Float` slightly below the decimal value and gives `0.0001`; the layout therefore computes with integers and Fractions (§W8).
3. **Names** (`GtPdfwName named: aString`): `/`, then the UTF-8 bytes of the string, every byte outside `16r21`–`16r7E` and every byte of
   `#()<>[]{}/%` written `#` and two uppercase hex digits: `GtPdfwName named: 'A B'` → `/A#20B`. An empty name raises `GtPdfwWriterError`.
4. **Literal strings**: `(`, the bytes with `\` → `\\`, `(` → `\(`, `)` → `\)`, bytes below `16r20` and above `16r7E` → `\` and three
   octal digits, `)`. A destination name is the literal string of its UTF-8 bytes (everywhere it is written). A URI is the literal string
   of its bytes after every character outside `16r21`–`16r7E` has been percent-encoded from its UTF-8 bytes.
5. **Hex strings**: `<`, two uppercase hex digits per byte, `>`. Used for glyph codes (§W7.4) and `/ID`.
6. **Text strings** (outline titles, information, §W5): `GtPdfwLiteralString textString: aString` — when every character is in
   `16r20`–`16r7E`, those bytes; otherwise `FE FF` followed by UTF-16BE (surrogate pairs above `16rFFFF`).
7. **Arrays**: `[`, elements separated by one space, `]`; empty `[]`. **Dictionaries**: `<<`, a space, the `/Key value` pairs separated
   by one space, a space, `>>`; empty `<< >>`. Keys in insertion order; adding an existing key replaces its value in place. In readable
   mode (§W4.4) a dictionary with more than 4 entries is written `<<` LF, one `/Key value` LF per entry, `>>`, without indentation; a
   nested dictionary follows the same rule by its own entry count. Arrays always stay on one line.
8. **References**: `N 0 R`. The generation is always 0.
9. **Indirect objects**: `N 0 obj` LF, the value, LF, `endobj` LF.
10. **Streams**: the dictionary, LF, `stream` LF, the data, LF, `endstream`. The dictionary holds the keys this document lists for it,
    in that order, then `/Length` (the byte count of the written data, always a direct integer: a stream's data is complete before it is
    written), then `/Filter /FlateDecode` when compressed (`/Filter /DCTDecode` for JPEG data). Examples here that show `/Length` or
    `/Filter` elsewhere only list the keys.
11. Line ends are LF everywhere.
12. `null`, `true`, `false`.

### W4.3 The file writer
`GtPdfwFileWriter on: aGtPdfwByteSink` writes one file, in the write mode of its sink:
- **Header**: `%PDF-` and the mode's header version (`1.7` unless changed, §W4.4) LF, then `%` and the bytes `16rE2 16rE3 16rCF 16rD3`, LF.
- **Numbers**: `reserve` answers a `GtPdfwReference` with the next object number (1, 2, 3, …). `write: aValue as: aReference kind:
  aString` writes the indirect object at the current offset and records the offset, the MD5 of the object's bytes (from the `N` of
  `N 0 obj` to the LF after `endobj`, inclusive) and the kind (a short name: `Catalog`, `Pages`, `Page`, `Content`, `Font`, `CIDFont`,
  `FontDescriptor`, `FontFile`, `ToUnicode`, `Image`, `SoftMask`, `Form`, `ExtGState`, `Annotation`, `Outlines`, `OutlineItem`,
  `Names`, `Info`, `Resources`, `AnnotationArray`, `Metadata`, `OutputProfile`). Writing a number twice, or finishing with a reserved number not written, raises
  `GtPdfwWriterError`.
- **Finish** (`finishWithRoot: aReference info: aReferenceOrNoInformation`): `xref` LF, `0 <size>` LF, `0000000000 65535 f` and then one entry
  per object in object-number order, `<offset, 10 digits> 00000 n`, each entry followed by a space and LF (20 bytes); then `trailer` LF,
  the trailer dictionary, always on one line whatever the mode, `<< /Size <size> /Root <ref> /Info <ref> /ID [<id> <id>] >>` (no
  `/Info` without an information dictionary, no `/ID` when the mode's `/ID` rule writes none) LF,
  `startxref` LF, the offset of `xref` LF, `%%EOF` LF.
- **`/ID`**: written by the mode's `/ID` rule (§W4.4). `GtPdfwContentDocumentId` (the default): the MD5 of the concatenation of the
  per-object MD5s, in writing order, written twice as hex strings; `GtPdfwFixedDocumentId bytes: aByteArray` (at least one byte):
  those bytes, twice; `GtPdfwNoDocumentId`: no `/ID`. The file writer's `documentId` is the content MD5 whatever the rule.
- It keeps per object only its offset, its MD5 (16 bytes) and its kind; never the written bytes.

`GtPdfwByteSink` (abstract): `GtPdfwMemorySink` (a `ByteArray` write stream, `contents`) and `GtPdfwFileSink` (`on: aFileReference`: a
binary write stream on `<name>.part`, renamed to the target name by `finish`, so a failed export never leaves a file under the real
name). Both count the position and know the write mode that values are written in (`GtPdfwMemorySink mode:`, `GtPdfwFileSink
on:mode:`): a dictionary or a stream follows the mode of the sink it is written on, and `GtPdfwFileWriter on: aByteSink` writes in its
sink's mode.

### W4.4 Write modes
`GtPdfwWriteMode` (abstract): `GtPdfwReadableMode` and `GtPdfwCompactMode`.
- **Readable** (default of `pdfBytes`, `execution`, the player and the debugger): content streams uncompressed, each content command
  preceded by its comment line (§W6.4), dictionaries by rule 7.
- **Compact** (default of `writeTo:` and of Lepiter exports): content streams compressed, no comment lines (and no command description is built for them), dictionaries on one line.
- In both modes, font files, ToUnicode CMaps, raster image samples and soft masks are compressed; JPEG data is passed through. An
  empty content stream is written empty (not compressed) in both modes.
- Compression: the bytes the mode's deflater answers; the default, `GtPdfwSmalltalkDeflater`, answers what `ZLibWriteStream` writes for
  the whole data at its default level. Every Flate stream of a document (content, font files, ToUnicode CMaps, samples, soft masks,
  the output profile) goes through the deflater of the mode it is written in: a stream asks for Flate with `GtPdfwFlateRequest new`, and when the stream is written the mode resolves it into a `GtPdfwDeflaterEncoding` with its deflater (`aWriteMode flateEncoding`), as it resolves `GtPdfwContentRequest`. A request cannot encode: only the encodings it resolves to (`GtPdfwResolvedEncoding`: `GtPdfwPlainEncoding`, `GtPdfwDeflaterEncoding`, `GtPdfwDctEncoding`) encode data and add the `/Filter` entry.
- **Options.** A mode is a value; each option answers a new mode with the other settings kept: `withDeflater: aDeflater`
  (`GtPdfwDeflater>>deflate: aByteArray` answers the zlib bytes), `withHeaderVersion: aString` (`1.4`, `1.5`, `1.6`, `1.7` or `2.0`,
  default `1.7`; GtPdfw uses soft masks and constant alpha, which need 1.4; another value raises `GtPdfwWriterError`),
  `withDocumentId: aDocumentIdRule` (§W4.3) and `withConformance: aConformance` (`GtPdfwNoConformance` by default, or `GtPdfwPdfA2b`,
  §W5.11; the conformance checks the mode after every option).

### W4.5 Order of reserving and writing (streaming)
1. Header. Reserve the catalog (object 1) and the page-tree root (object 2).
2. When a page begins: reserve its page object, then its content stream.
3. On first use in the document: reserve an image (then its soft mask, when it has one), a form, a graphics state, a font's five objects
   (Type0, CIDFont, descriptor, font file, ToUnicode, in this order). A form's own images, graphics states and fonts are first used when
   the form's commands run (§W5.5).
4. When a page ends: reserve its link annotations in order; write its content stream; then every form, image (followed by its soft mask)
   and graphics state first used on it, interleaved in first-use order; then its link annotations; then the page object. Then drop the
   page's content bytes.
5. At a deferred-pages command: for each of its pages in order, reserve the page object, its resource dictionary, its content stream and
   its annotation array, in this order, and write the page object (§W5.10).
6. At finish: the deferred pages' content (§W5.10: per page its content stream, the forms, images and graphics states first used on it,
   its link annotations, its annotation array, its resource dictionary); then the fonts in first-use order, each in the order of item 3;
   the page tree; the outline (reserve and write the outline dictionary, then its items in pre-order); the name tree (reserved and
   written now); the information dictionary (reserved and written now); with PDF/A-2b the metadata stream and the output profile (§W5.11, each
   reserved and written now); the catalog; xref and trailer.

### W4.6 Bytes and files
`pdfBytes` and `execution` use a `GtPdfwMemorySink`; `writeTo:` uses a `GtPdfwFileSink`.

