Editing or writing PDFs; encryption/decryption; decoding image filters (`/DCTDecode`, `/CCITTFaxDecode`, `/JPXDecode`, `/JBIG2Decode`) and `/Crypt` in Smalltalk (their data stay encoded, §6 rule 5; the backend decodes everything);
Type3 glyph procedures as separate content sources; transparency group semantics beyond listing the markers; text extraction
quality; making a PDF generator traceable (a later step); a polished UI beyond the views listed.
Phase 5 in particular does not: move the operators' behaviour (`interpret:with:`, `addExpectedUnitsOf:to:`, `shownStringsOf:`,
`explanationOf:`, the block role, the cross-check names) from the operators to the operation types; change how changed operations are
paired (§8.4.3 stays by operator name, so a `Tj` in A and a `TJ` in B stay a deleted and an inserted operation); give deleted, inserted
or same operations a class per type; decode text without a backend (no `/ToUnicode` or encoding tables in Smalltalk); render inline
images or shadings in a view.

