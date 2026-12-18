**Verbs and nouns.** Commands are the steps that write a PDF, explored before and while writing. Pages, fonts, images, forms and annotations are what the file consists of, explored while and after writing. Having both lets each question be asked at its own level.

**Commands are values.** A command never changes and carries its complete state, so executing it again writes the same bytes. A player can therefore step back by replaying, and a step in the debugger is an ordinary method call.

**Determinism.** Nothing in the output depends on the clock, on random numbers, on identity hashes or on dictionary order, and numbers are written by fixed rules from their exact values. Given the same commands, image and font data, the writer writes the same bytes, which can therefore be compared byte for byte with facts computed independently of the writer. A Lepiter export repeats byte for byte only when its figures come from a filled figure cache and the values its labelled examples show do not change between runs.

**Whole-number widths.** Glyph widths and the other font metrics are whole thousandths of an em ([`thousandthsOf:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFontFace.class.st#L294)), and the layout measures with the same numbers that the file states. Viewers disagree about fractional widths: some round them, some cut them off, some keep them. With whole numbers, every viewer puts each glyph where the layout did; for the fonts that GT ships, whose metrics already are thousandths of an em, nothing is rounded at all.

**Streaming.** Objects are written as soon as they are complete, and what lives on is small: offsets, digests, references and names. Long-lived objects keep a summary of where they come from instead of the blocks or commands themselves, so a whole book passes through without being held in memory.

**A preview of its own.** The preview draws the commands with Sparta instead of rendering the PDF, so a step can be seen without writing or reading a file. mutool and the gt4pdf inspector ([What gt4pdf shows](What-gt4pdf-shows)) check the written file independently.

**No silent loss.** When the writer cannot do exactly what was asked, it takes a documented fallback and records a problem with the place it comes from. Only misuse stops a document.

**Variants as classes.** Write modes, recording and halt policies, link targets, page-label styles, figure policies, problems, and the settings of faces and modes (missing-glyph policies, width rules, coverages, deflaters, identifier rules, conformances) are class hierarchies, and absent things are null objects. Views rely on the protocol of what they show and do not break on a missing part.

**Checked by the inspector.** The examples read back the PDFs they write with the gt4pdf inspector: each file has no findings and the expected number of pages. On the pages an example records, the operators found are compared with those each command recorded, and the text of every shown string with the text of its glyph run.

**Settings as copies.** Faces are shared: the fonts cache keeps one face per family, weight and style, and a document keeps one font resource per face. A face setting such as a missing-glyph policy therefore answers a configured copy and leaves the shared face alone. Write modes are values, so their options answer new modes in the same way. The figure cache stores faces by family, weight and style only, so it accepts only the shared faces and refuses a configured copy rather than reading it back without its settings.

**A profile from the standard.** PDF/A needs a colour profile in the file. Instead of shipping a profile file, [`GtPdfwSrgbProfile`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwSrgbProfile.class.st) computes one from the primaries, white point and decoding curve that the sRGB standard defines, with integer arithmetic for the curve, so that every platform writes the same bytes.

