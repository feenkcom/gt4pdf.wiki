## Fonts from Glamorous Toolkit
GtPdfw embeds TrueType fonts. [`GtPdfwFonts`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFonts.class.st) answers the faces of the fonts that GT ships, by family, weight and style, taking the nearest weight the family has; shortcuts such as [`sansRegular`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFonts.class.st#L111) or [`monoBold`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFonts.class.st#L71) answer faces of Source Sans Pro and Source Code Pro. [`GtPdfwTrueTypeFile`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwTrueTypeFile.class.st) reads the tables of a font file, and rejects fonts that are not TrueType outlines or that forbid embedding.

## A face
A [`GtPdfwFontFace`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFontFace.class.st) gives the metrics of its font in whole thousandths of an em, the numbers that both the layout and the written file use, maps characters to glyphs and answers the outline of each glyph. Its Glyphs view draws the face's glyphs from those outlines alone, without the font renderer.

![GtPdfwFontExamples>>#sansRegularFace](images/Fonts-and-text-1.png)

## Glyph runs
Text becomes a [`GtPdfwGlyphRun`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwGlyphRun.class.st): one entry per character, with its glyph, its text and its advance. There is no kerning, no ligatures and no shaping. By default, a character the face has no glyph for is drawn with the `.notdef` glyph, keeps its text, and gives the document a missing-glyph problem.

## Codes
A content stream shows codes, not characters. For each face a document uses, a [`GtPdfwFontResource`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFontResource.class.st) gives a code to each distinct pair of glyph and text in the order of first use and never changes it, so a page's content stays as it was written; it also remembers the first command that used each code. The Codes view of the resource of a page that shows Hello, World lists them.

![GtPdfwFontExamples>>#helloWorldCodes](images/Fonts-and-text-2.png)

## Font objects and subsets
When the document finishes, each font resource writes a composite font with its descendant font, its descriptor, the embedded font file and a map from codes back to Unicode. The embedded file is a subset: glyph 0, then the glyphs of the codes in code order, then the components of composite glyphs that are not in it yet. Its tag is derived from the codes, so the same text always gives the same font name.

## Copying text
Since every code has its text in the Unicode map, text copied from the PDF gives back the original characters, also those drawn with `.notdef` by the default policy.

## Missing glyphs, widths and coverage
A face has three settings, each changed by an option that answers a copy on the same font file, because the faces of [`GtPdfwFonts`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFonts.class.st) are shared. A missing-glyph policy ([`GtPdfwMissingGlyphPolicy`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwMissingGlyphPolicy.class.st)) says what a character without a glyph becomes: `.notdef` with its text or without it, or a substitute character such as a space, which can take no room in the layout and need not count as a problem. A width rule ([`GtPdfwWidthRule`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwWidthRule.class.st)) rounds the thousandths of the metrics or rounds them down. A coverage ([`GtPdfwCharacterCoverage`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCharacterCoverage.class.st)) can limit a face to a set of characters, so that the others count as missing although the font draws them. The example answers the glyph run of Hello, World in a face limited to five characters; its Glyphs view shows glyph 0 for the characters outside the five.

![GtPdfwFontExamples>>#limitedCoverage](images/Fonts-and-text-3.png)

