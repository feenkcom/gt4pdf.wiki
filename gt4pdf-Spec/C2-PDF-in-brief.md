A PDF has four layers: (1) **file syntax** — header, numbered objects, cross-reference (xref) tables or streams, trailers,
`startxref`, `%%EOF`; incremental updates append new revisions; (2) **document structure** — catalog, page tree, pages with
resources, annotations, outlines, destinations; (3) **content streams** — a postfix operator language (`q`, `cm`, `re`, `f`, `BT`, `Tf`,
`Tj`, `Do`…) executed in order; (4) **fonts** — the bytes shown by `Tj` are codes; the font's encoding or CMap splits them into
glyphs, and its `/ToUnicode` gives their text. Part A reads all four; Part B writes all four, and uses Part A to check what it wrote.

MuPDF's `mutool` is found as Part A §4.4 says: in the image's `libraries-extra` folder where GT distributions ship it (Windows), and
otherwise as `mutool` on the `PATH`. Both parts use it only as an optional backend or check: everything works without it, and examples
that need it assert nothing about its results when it is missing.

