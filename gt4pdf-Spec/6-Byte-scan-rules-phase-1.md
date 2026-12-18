`GtPdfiScanner` works on the bytes alone and never fails: whatever it cannot recognize becomes a segment and a finding.
It is a **sequential** scan: it reads the file from start to end and recognizes one top-level construct at a time, so nothing inside an
object (in particular nothing inside stream data) is ever taken for a header, an `xref` or a `%%EOF`. `reference/anatomy.py` implements
rules 1–10, with these simplifications (none of them matters for any fixture): it parses dictionaries with regular
expressions instead of a COS parser, it has no `/XRefStm` handling, it does not detect malformed objects, and it does not treat
`stream` without an EOL as a stream. On all fixtures its segments cover every byte exactly once; f6 and f9 exercise rules 6, 7 and the
compressed-entry check. None of the simplifications matters for any corpus document either (none has `/XRefStm`, a malformed object
or `stream` without an EOL), and on all 22 corpus PDFs the segments cover every byte exactly once. Three corpus documents use object
streams and xref streams: `c08-xref-streams.pdf` (two revisions of xref streams, 7 + 1 compressed entries, a free entry and missing
object numbers) and `p2-watermark-background.pdf` / `p2-watermark-foreground.pdf` (6 compressed entries each); all 20 compressed
entries are consistent, so the corpus exercises rules 6, 7 and the compressed-entry check over several revisions.

Whitespace below means the PDF whitespace bytes (space, tab, CR, LF, FF, NUL); an end-of-line (EOL) is CRLF, LF or CR.

1. **Header**: `%PDF-x.y` at offset 0. If found later within the first 1024 bytes, the bytes before it are an unrecognized segment
   (+ `GtPdfiUnrecognizedBytesFinding`). If not found, the version is `GtPdfiNoVersion`, the scan reports `GtPdfiMissingHeaderFinding`,
   and scanning starts at offset 0 with rule 2. The **header segment** runs from `%PDF` to the end of its line including the EOL, plus
   every directly following comment line (a line starting with `%` that is not `%%EOF`) with its EOL.
2. **Top-level loop** — at the current position, the first rule that applies:
   - whitespace or a comment (`%` to the end of the line, not `%%EOF`) → a **whitespace segment** covering the maximal run of
     whitespace and comments (comments are whitespace in PDF syntax);
   - `%%EOF` → an **EOF segment** of exactly those 5 bytes;
   - `<num> <gen> obj` followed by whitespace or a delimiter → an **object segment** from the first digit to the end of the `endobj`
     keyword (rule 3);
   - `xref` followed by whitespace → an **xref table segment** from `xref` to the end of the EOL of its last row (rule 4);
   - `trailer` → a **trailer segment** from `trailer` to the end of the dictionary's closing `>>`;
   - `startxref`, whitespace, digits → a **startxref segment** from `startxref` to the end of the digits;
   - anything else → an **unrecognized segment** (+ `GtPdfiUnrecognizedBytesFinding`) up to the next line start (a position right after
     CR or LF) where an object header, `xref`, `trailer`, `startxref` or `%%EOF` begins, or to the end of the file. Whitespace and
     comments do not end it.
3. **Objects**: parse the value with `GtPdfiObjectParser` (full COS syntax: comments, literal strings with escapes and nesting (an unescaped EOL stays as written: CR LF is two bytes, as MuPDF 1.25 reads it (§4.3 item 15), although
   PDF 32000-1 §7.3.4.2 reads CR and CR LF as one LF; f16), hex strings
   with whitespace and odd digit count, names with `#xx` escapes, numbers like `-.5` and `4.`, arrays, dictionaries, `R` references,
   `true`/`false`/`null`). Streams: after the dictionary, `stream` followed by CRLF or LF (CR alone, or no EOL at all, is accepted with
   `GtPdfiNonStandardStreamEolFinding`); the data starts after that EOL and its length is `/Length`. An indirect `/Length` is resolved
   to the definition of that object nearest **before** the stream object in the file, or, if there is none, the first one after it.
   After the data, optional whitespace and then `endstream` must follow; otherwise use the **first `endstream` after the start of the
   data** (not after start + `/Length`: in a file whose line ends were all converted to CR, `/Length` is too long) as the end of the data — without
   the one EOL (CRLF, LF or CR) directly before that `endstream` — and report `GtPdfiStreamLengthFinding`. A missing or unresolvable `/Length` is handled the same way. After the value (or
   `endstream`), optional whitespace and `endobj` end the object. Malformed objects (`GtPdfiMalformedObjectFinding`, subject the
   object segment): bytes other than whitespace between the value and `endobj` are kept inside the object segment; if no `endobj`
   comes before the next line start where another top-level construct begins, the object segment ends after its value (or after
   `endstream`).
4. **Xref tables**: after `xref`, subsections `first count` (each on its own line), then rows: 10 digits, space, 5 digits, space, `n` or `f`,
   then an EOL, matched **longest first**: `" \r\n"`, then `" \r"`, `" \n"`, `"\r\n"`, then `"\r"`, `"\n"`. Standard (20-byte rows):
   `" \r"`, `" \n"`, `"\r\n"`; the others are accepted with one `GtPdfiNonStandardXrefRowFinding` per section. A trailer `/XRefStm`
   offset: read that xref stream as part of the same revision (no finding).
5. **Stream decoding** (PDF 32000-1 §7.4): the scanner decodes **every** stream through its filter chain. The filters of `/Filter`
   (absent, a name, or an array; an empty array means no filter) apply in order. A filter array takes the dictionaries of a
   `/DecodeParms` array at the same positions and a single filter a `/DecodeParms` dictionary, as MuPDF and pdf.js pair them; a missing
   entry, `null`, or a `/DecodeParms` of the other form means the defaults. `/Filter`, `/DecodeParms`, the items of their arrays and the
   values of a parameter dictionary may be indirect (§7.3.10): they resolve in the table of the stream's owner (§5.3), so the scanner
   decodes such a stream at the end of the scan, once the effective scanned table exists (rule 10; the members of an object stream
   decoded so late are not read, rule 7). A reference among them that names no object is malformed (`the /DecodeParms reference 9 0 R
   names no object`). `GtPdfiStreamDecoder` builds one `GtPdfiStreamFilter` per filter,
   one class per standard filter, ending in `GtPdfiNoFilter`, which answers the `GtPdfiDecodedStream`:
   - `/ASCIIHexDecode` (§7.4.2): pairs of hexadecimal digits in either case, whitespace ignored; `>` ends the data (bytes after it are
     ignored); an odd final digit is followed by an implied 0. Any other byte is malformed.
   - `/ASCII85Decode` (§7.4.3): five digits `!` to `u` give four bytes (a group above 2^32 − 1 is malformed); `z` gives four zero bytes,
     only between groups; whitespace is ignored, also inside a group and between `~` and `>`; `~>` ends the data (a `~` followed by anything else is
     malformed); a final partial group of
     n digits (2 to 4) gives n − 1 bytes, a single final digit gives no byte and is ignored, as MuPDF does: the bytes before it stay decoded, and the problem gives a `GtPdfiStreamDecodeFailedFinding` (e.g. `object 4: ASCII85Decode: the final group has a single digit, which gives no byte and is ignored`). Any other byte is malformed.
   - `/LZWDecode` (§7.4.4.2): codes of 9 to 12 bits, most significant bit first; 256 clears the table, 257 ends the data. After each new
     table entry the code width grows by one when the table size plus `/EarlyChange` (0 or 1, default 1; another value is malformed) reaches 2^width, up to 12; a
     full table (4096 entries) takes no more entries. A code beyond the next table entry is malformed.
   - `/FlateDecode`: `(ZLibReadStream on: aByteArray) upToEnd`, Pharo's Compression package, after a check of the zlib header (RFC 1950 §2.2: the first two bytes a multiple of 31, the
     compression method 8, no preset dictionary). Any `Error` signalled while inflating (also the resumable `CRCError` signalled for a
     missing or wrong Adler-32 checksum: do not resume it) is malformed data. The reason names the problem (e.g. `the compressed data
     end too early`), never the text of the Smalltalk error.
   - `/RunLengthDecode` (§7.4.5): a length byte 0 to 127 copies the next length + 1 bytes, 129 to 255 repeats the next byte 257 − length
     times, 128 ends the data. A run that goes past the end of the data is malformed.
   - Data without their end marker (`>`, `~>`, the code 257, the byte 128) end with the stream data, without a finding.
   - **Predictors** follow `/FlateDecode` and `/LZWDecode` (§7.4.4.4), from the decode parameters of that filter: `/Predictor` 1 (none),
     2 (TIFF: every component is stored as its difference to the same component of the pixel on its left; 1, 2, 4, 8 or 16 bits per
     component) or 10–15 (PNG: every row starts with its filter type — 0 None, 1 Sub, 2 Up, 3 Average, 4 Paeth), using `/Columns`,
     `/Colors`, `/BitsPerComponent` (defaults 1, 1, 8; bytes per pixel = ⌈colors × bits / 8⌉, as MuPDF, pdf.js and xpdf count them;
     row length = ⌈columns × colors × bits / 8⌉). A value that is not an integer (e.g. `/Columns 1.5`, `/Predictor /Foo`), fewer than one
     column or colour, another bit depth, and a row (for PNG with its filter-type byte) longer than all the data are malformed: no row is
     allocated beyond the data, whatever the parameters, and empty data stay empty. A last row cut short is decoded as far as it goes, as
     MuPDF decodes it. A PNG row filter type above 4 is decoded as None, as MuPDF does; the stream stays decoded, and the problem gives a
     `GtPdfiStreamDecodeFailedFinding` (e.g. `object 6: the PNG row at offset 0 has the unknown filter type 7 and is decoded as None`).
   - **Image filters** (`/DCTDecode`, `/CCITTFaxDecode`, `/JPXDecode`, `/JBIG2Decode`) are not decoded: a reader needs no image samples
     to read the document. When the last filter is an image filter, the filters before it are decoded and the result is kept as
     `GtPdfiEncodedImageData` (the encoded bytes, the image filter and its decode parameters), without a finding.
   - Other filter names (`/Crypt`, the abbreviated names, which only inline images use, or any other value), a filter after an image
     filter, and other predictor values (3–9, above 15) give `GtPdfiUnsupportedEncodingStream`, a `GtPdfiUndecodedStream` with the reason,
     and one `GtPdfiUnsupportedFeatureFinding` per document and feature (e.g. `filter /Crypt`, `predictor 5`).
   - Malformed data in a filter or a predictor give `GtPdfiDecodeFailedStream`, a `GtPdfiUndecodedStream` with the reason, and
     `GtPdfiStreamDecodeFailedFinding` (subject the object), whose description names the object, the filter and the problem, e.g.
     `object 4: ASCII85Decode failed: the byte 7B at offset 15 is not a base-85 digit`. Decoding never signals an error, whatever the data and
     the parameters.
6. **Xref streams**: object segments whose dictionary has `/Type /XRef`: decode (rule 5), use `/W`, `/Index` (default `[0 /Size]`),
   `/Size`, `/Prev`. A field of width 0 takes its default: field 1 (type) = 1, fields 2 and 3 = 0.
7. **Object streams**: objects with `/Type /ObjStm`: decode, read `/N` pairs `num offset` from the start, objects start at
   `/First + offset`. Their ranges are in the `GtPdfiDecodedStream` of the object stream, from `/First + offset` to the start of the next
   object (or the end of the decoded data), without trailing whitespace; they belong to the revision of the object stream.
   They are objects but not segments.
8. **Revisions**: revision *i* covers the segments after the previous EOF segment (or from offset 0) up to and including the *i*-th EOF
   segment; segments after the last EOF segment belong to no revision. A file without any EOF segment is one revision covering the whole
   file, with `GtPdfiMissingEofFinding`.
   **Linearized files** (ISO 32000-1 Annex F): a file is linearized when its first object segment in file order has a dictionary with the
   key `/Linearized`. Its first EOF segment ends the first-page section (the linearization dictionary, the first-page xref and its
   trailer), not a revision: revision 1 goes on to the next EOF segment. Later EOF segments end revisions as usual (an incremental
   update of a linearized file). f13.
9. **Checks** — "object header" means an object segment found by the sequential scan (rule 2), in any revision:
   - an in-use entry's declared offset must be the start of an object segment with the same number and generation → otherwise
     `GtPdfiXrefOffsetDriftFinding` (subject: the entry; it reports the declared offset and the offsets of that object's segments);
   - an in-use entry at offset 0 (`0000000000 65536 n`: iText 2 writes deleted objects so, and MuPDF lists them as missing) is free
     and is not checked; each section with such entries raises one `GtPdfiZeroOffsetXrefEntryFinding` (subject the section, f19);
   - a compressed entry's object stream must exist and contain that object at the given index → otherwise `GtPdfiXrefOffsetDriftFinding`;
   - each `startxref` value and each `/Prev` must be the start of an xref table segment or of an xref stream object segment →
     otherwise `GtPdfiStartxrefMismatchFinding` (one per bad `startxref`, subject the startxref segment; one per bad `/Prev`, subject the section).
     In a linearized file the first `startxref`, the first-page section's, is not checked: readers ignore it and writers often write 0 (f13).
   The same object number defined in two revisions is normal (f3) and is not a finding.
10. **Effective scanned table**: built from the object segments and object-stream objects (not from xref offsets, which may be wrong):
    for each object number, the last definition in revision order (within a revision, in file order; objects in an object stream take the
    position of the object stream; objects after the last `%%EOF`, which belong to no revision, come after all revisions). A number whose
    most recent xref entry (in the latest revision whose xref mentions it) is free is removed; within a revision, xref stream entries
    override xref table entries (in hybrid files the table marks compressed objects free and the `/XRefStm` stream gives them).
11. If the trailer has `/Encrypt`, do not decode streams other than xref streams (they are never encrypted, PDF 32000-1 §7.6.1); report
    `GtPdfiUnsupportedFeatureFinding` (encryption).

