A PDF has four layers: (1) **file syntax** — header, numbered objects, cross-reference (xref) tables or streams, trailers,
`startxref`, `%%EOF`; incremental updates append new revisions; (2) **document structure** — catalog, page tree, pages with
resources, annotations; (3) **content streams** — a postfix operator language (`q`, `cm`, `re`, `f`, `BT`, `Tf`, `Tj`, `Do`…)
executed in order; (4) **fonts** — the bytes shown by `Tj` are codes; the font's encoding or CMap splits them into glyphs.

The user must be able to see, for any PDF: the bytes and how they divide into sections; every object; every operator with its
byte range; and **which operator produced which mark on the rendered page** (and back: click a mark, get the operator).
For two PDFs: what changed, at object level and at operator level, and where on the page.

Verified facts this design rests on:
- MuPDF (`mutool`, located as in §4.4; its folder says 1.24.2, the binary reports **1.25.0**; all facts are for 1.25.0) reports, per
  page, the drawing events in emission order with geometry. Matching them to our own tokenized operators by the rules in §7
  attributes every rendered unit except those of appearances MuPDF synthesizes itself (no operators exist for them).
- MuPDF's JavaScript can only *extract*; it runs out of memory on real work. All interpretation is done in Smalltalk.
- GtPdfi has its own object parser and content-stream interpreter; it uses no PDF library of the image.

