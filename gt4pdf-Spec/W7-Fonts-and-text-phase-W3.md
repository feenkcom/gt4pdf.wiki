### W7.1 TrueType files
`GtPdfwTrueTypeFile bytes: aByteArray` reads a TrueType file (`sfnt` version `16r00010000` or `true`). A CFF-based OpenType file (`OTTO`),
a collection (`ttcf`), or a file missing one of `head`, `hhea`, `maxp`, `hmtx`, `loca`, `glyf`, `cmap`, `name`, `post` raises
`GtPdfwUnsupportedFontError` naming what is missing; so does an `OS/2` `fsType` with bit 1 set (restricted embedding).
`GtPdfwTrueTypeFile subsetBytes: aByteArray` reads a subset written by §W7.6: `cmap` is then not required.
It reads:
- `head`: unitsPerEm, bounding box, indexToLocFormat; `hhea`: ascender, descender, lineGap, numberOfHMetrics; `maxp`: numGlyphs; `hmtx`;
  `post`: italicAngle (16.16 fixed), isFixedPitch; `OS/2` (when present): fsType, usWeightClass, sCapHeight (version ≥ 2; otherwise the
  ascender is the cap height);
- `name`: the PostScript name (name ID 6): platform 3 encoding 1 language `16r409`, else any platform 3 encoding 1, else platform 1
  encoding 0; without one, the family name (ID 1) with spaces removed;
- `cmap`: the first of (3,10) format 12, (3,1) format 4, (0,4) format 12, (0,3) format 4;
- `loca`/`glyf`: the byte interval of each glyph; for a composite glyph (numberOfContours < 0) its components (glyph index, the offset of
  its index field, flags, arguments, transform);
- outlines (§W7.7).

### W7.2 Faces
`GtPdfwFontFace file: aTrueTypeFile` gives metrics in whole thousandths of an em: `(value * 1000 / unitsPerEm + (1/2)) floor`, rounded half up as MuPDF reads widths (the GT fonts have
unitsPerEm 1000, so their metrics are the font's values). Widths, advances and line metrics use these integers in the layout and in the PDF alike: viewers read fractional widths differently (MuPDF rounds them, PDFium truncates them, pdf.js keeps them), and whole numbers make every viewer place each glyph where the layout put it (a substitute with zero advance, §W7.3, is the one
deliberate exception). A face also has three settings, each set by an option that answers a copy on the same file (faces are shared: the cached face never
changes, and the copy gets its own font resource, §W7.4): `withMissingGlyphPolicy:` (§W7.3), `withWidthRule:` — `GtPdfwRoundedWidths`
(the default, the rule above) or `GtPdfwFloorWidths` (`(value * 1000 / unitsPerEm) floor`, rounding down also negative metrics), followed by every metric in thousandths,
in the layout and in the PDF — and `withCoverage:` — `GtPdfwFullCoverage` (the default) or `GtPdfwLimitedCoverage characters:
aCollection`, outside which `glyphOf:` answers 0 as if the cmap did not map the character. The Summary view shows the three.
`GtPdfwFonts` (class side, cached, §W1) answers faces from `BrGlamorousFonts fontSpecifications`:
`face: aFamilyName weight: aNumber italic: aBoolean` answers the face of that family and style whose weight is nearest to `aNumber` (ties:
the lighter); shortcuts `sansRegular` (Source Sans Pro 400), `sansItalic`, `sansBold` (700), `sansBoldItalic`, `monoRegular`
(Source Code Pro 400), `monoItalic`, `monoBold`, `monoBoldItalic`. `GtPdfwFontFace fromFile: aFileReference` reads any other TrueType
file. `glyphOf: aCharacter` (cmap; 0 when unmapped or outside the coverage), `textOfGlyph: aGlyphIndex` (the lowest code point the cmap maps to the glyph, as a
one-character string; empty when none).

### W7.3 Glyph runs
`aFace glyphRunFor: aString size: aNumber` answers a `GtPdfwGlyphRun` (face, size, entries): one entry per character (a Pharo
`Character` is a code point): the glyph from the cmap, the character's text, the advance (font units from `hmtx`) and an adjustment (0;
only a run built from its entries, `GtPdfwGlyphRun face:size:entries:missingCharacters:`, has others). A character without a glyph gets its entry from the face's **missing-glyph policy** (`GtPdfwMissingGlyphPolicy`,
`entryFor:of:missing:` and `advanceIn:`): `GtPdfwNotdefForMissingGlyphs new` (the default) gives glyph 0 (`.notdef`) with the
character's text and the advance of glyph 0, and `GtPdfwNotdefForMissingGlyphs withoutText` the same with an empty text (no ToUnicode
entry); both record the character as missing. `GtPdfwSubstituteForMissingGlyphs character: aCharacter zeroAdvance: aBoolean
originalText: aBoolean recordsProblem: aBoolean` gives the glyph of the substitute, with the original character's text or the
substitute's, an advance of 0 or the substitute's, and records the character as missing only when asked; a zero advance changes only
the layout and the run's width, the PDF still advances by the substitute's `/W`. A substitute the face cannot show itself (unmapped,
or outside the coverage) gives what `GtPdfwNotdefForMissingGlyphs new` gives, problem included, whatever the policy says. The layout
measures a character with `widthOfCharacter:`, so it uses the policy's advance. The run records the missing characters;
executing a text command on the PDF target records a `GtPdfwMissingGlyph` (face, character) with the command's origin summary in the
document writer. `GtPdfwGlyphRun glyphs: anArray face: aFace size: aNumber` builds a run from glyph ids, each with the
text `textOfGlyph:` gives (vector figures, §W11.8). `width` answers the width as the `TJ` operator draws it, in points: the sum of the advances (each advance in whole thousandths, §W7.2, `× size / 1000`)
less the adjustments (`adjustment × size / 1000`);
`ascent` and `descent` the face's `hhea` values at the size, in whole thousandths the same way. No kerning, ligatures or shaping (§W16).

### W7.4 Font resources and codes
For each face a document uses, the document writer keeps a `GtPdfwFontResource`: its resource name (§W5.1), the five references of §W4.5,
and its **codes**. A code is assigned to each distinct pair (glyph, text) in first-use order, starting at 1; code 0 is never written; every pair
used, glyph 0 included, gets a code from 1. The content of a page never changes later, and copying text from the PDF gives back the characters, also those the face cannot
show (with the default policy, each gets its own code on glyph 0). Per code the resource keeps the glyph, the text and the index of the first command that used it
(an integer). A text command writes its codes as 2-byte big-endian values in one hex string. A subset holds at most 65,535 glyphs,
`.notdef` included, so more than 65,534 codes in one resource raises `GtPdfwWriterError`.

### W7.5 Font objects (written at finish)
`TAG` is the subset tag: six letters; letter i (1–6) is `$A + (byte i of D \\ 26)`, where D is the MD5 of: the PostScript name in UTF-8,
then for each code 1…n its glyph index as 2 bytes big-endian, the UTF-8 bytes of its text and a 0 byte. `PS` is the PostScript name, `n`
the highest code, widths are the whole thousandths of §W7.2 (integers).
- Type0: `<< /Type /Font /Subtype /Type0 /BaseFont /TAG+PS /Encoding /Identity-H /DescendantFonts [r] /ToUnicode r >>`.
- CIDFont: `<< /Type /Font /Subtype /CIDFontType2 /BaseFont /TAG+PS`
  `/CIDSystemInfo << /Registry (Adobe) /Ordering (Identity) /Supplement 0 >>`
  `/FontDescriptor r /DW w0 /W [1 [w1 … wn]] /CIDToGIDMap /Identity >>`, `w0` the width of glyph 0.
- Descriptor: `<< /Type /FontDescriptor /FontName /TAG+PS /Flags f /FontBBox [..] /ItalicAngle a /Ascent .. /Descent .. /CapHeight ..
  /StemV 80 /FontFile2 r >>`; `f` = 32, + 64 when italicAngle ≠ 0, + 1 when isFixedPitch; the bounding box, ascent, descent and cap
  height in whole thousandths of an em (§W7.2), the italic angle in degrees by the real rule.
- Font file: the subset (§W7.6), `<< /Length1 <subset size> /Length .. /Filter /FlateDecode >>`.
- ToUnicode (compressed): exactly the CMap below, every line ending with LF (the last included), with one `beginbfchar` block per 100
  codes (`<k> beginbfchar` … `endbfchar`), each line `<cccc> <uuuu…>`: the code as 4 uppercase hex digits and its text as UTF-16BE in
  uppercase hex; code 0 and codes with empty text are not listed.

```
/CIDInit /ProcSet findresource begin
12 dict begin
begincmap
/CIDSystemInfo << /Registry (Adobe) /Ordering (UCS) /Supplement 0 >> def
/CMapName /Adobe-Identity-UCS def
/CMapType 2 def
1 begincodespacerange
<0000> <FFFF>
endcodespacerange
3 beginbfchar
<0001> <0048>
<0002> <0065>
<0003> <006C>
endbfchar
endcmap
CMapName currentdict /CIDResource defineresource pop
end
end
```

### W7.6 Subsets
Glyph i of the subset is the glyph of code i for i = 1…n, glyph 0 is `.notdef`; then the components of composite glyphs not yet present:
scan the subset's glyphs in index order from 1 (including those appended while scanning), and append each component, in its glyph's
order, that is not yet present. Component indexes inside copied composite glyphs are rewritten to the new indexes (a component that is
the glyph of several codes uses the lowest). Tables: `glyf` (the glyphs' bytes one after the other, no padding between them); `loca`
(long format, numGlyphs + 1 entries; an empty glyph has equal offsets); `head` (indexToLocFormat 1, checkSumAdjustment recomputed);
`hhea` (numberOfHMetrics = numGlyphs); `hmtx` (a full pair per glyph); `maxp` (numGlyphs); `post` (its original 32-byte header with the
version set to 3.0, nothing after it); and `name`, `OS/2`, `cvt `, `fpgm`, `prep` copied when present; no `cmap`. Fields not named here
are copied from the original. sfnt version `16r00010000`; table records sorted by tag; the tables' data in the order of the records;
searchRange, entrySelector and rangeShift by the OpenType rule; every table, the last included, zero-padded to a multiple of 4 bytes;
table checksums over the padded table (for `head` with checkSumAdjustment 0); `checkSumAdjustment = (16rB1B0AFBA − sum of the whole
file) \\ 2^32`. Composite glyphs that position components by point matching (`ARGS_ARE_XY_VALUES` clear) get their component indexes
rewritten like the others and keep their point numbers.

### W7.7 Outlines (for the preview and the Glyphs views)
`aFace outlineOf: aGlyphIndex` answers a `GtPdfwGlyphOutline`: contours of line and quadratic segments in font units (an implied on-curve
point between two off-curve points; a contour starting off-curve starts at the midpoint), composite glyphs flattened with their offsets
and transforms (point-matched components placed at offset 0); a composite glyph that contains itself, directly or through its
components, raises `GtPdfwUnsupportedFontError`.

