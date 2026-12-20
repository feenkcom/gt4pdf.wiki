What of the PDF specification do the reader (GtPdfi) and the writer (GtPdfw) support? [`GtPdfsSpecification`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsSpecification.class.st) answers with a catalog of ISO 32000-1 (PDF 1.7), with notes where PDF 2.0 differs, and of PDF/A-2b (ISO 19005-2): its chapters and sections, numbered as in the standard, and in them the features. Enumerable parts are listed completely: the 73 operators of Annex A, the 10 standard filters, the colour space families, the font, annotation and action types, the entries of the document catalog. Broad areas, such as transparency or interactive forms, are one row each. The status of every feature on each side is derived from the code when the catalog is built, so it follows the code. The summary counts the statuses per chapter, as reader / writer:


| Part | Features | supported | partly supported | kept as data | reported unsupported | refused | not supported |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 7 Syntax and file structure | 103 | 39 / 32 | 1 / 1 | 60 / 0 | 3 / 0 | 0 / 0 | 0 / 70 |
| 8 Graphics | 109 | 61 / 36 | 5 / 2 | 43 / 0 | 0 / 0 | 0 / 1 | 0 / 70 |
| 9 Text and fonts | 71 | 38 / 32 | 6 / 2 | 26 / 0 | 0 / 0 | 0 / 5 | 1 / 32 |
| 10 Rendering | 1 | 0 / 0 | 0 / 0 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 1 |
| 11 Transparency | 2 | 0 / 0 | 1 / 1 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 1 |
| 12 Interactive features | 111 | 4 / 28 | 1 / 0 | 106 / 0 | 0 / 0 | 0 / 0 | 0 / 83 |
| 13 Multimedia | 1 | 0 / 0 | 0 / 0 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 1 |
| 14 Document interchange | 28 | 5 / 14 | 0 / 0 | 23 / 0 | 0 / 0 | 0 / 0 | 0 / 14 |
| PDF/A Archiving (ISO 19005-2) | 1 | 0 / 0 | 0 / 1 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| All chapters | 427 | 147 / 142 | 14 / 7 | 262 / 0 | 3 / 0 | 0 / 6 | 1 / 272 |


The view *Support* shows every feature with its status on each side, its limitations and its notes; click a row for the feature, its status and the methods the status comes from. The view *Gaps* lists the features that are not fully supported on one side at least, *Limitations* every limitation, and *Operators* the operators. A chapter ([`GtPdfsChapter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsChapter.class.st)) and a section ([`GtPdfsSection`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsSection.class.st)) have the same views *Summary*, *Support*, *Gaps* and *Limitations*, for their own features; a feature shows its chapter and section, its status, its limitations and, in *Sources*, every method its statuses and limitations come from; an area shows the features that decide its status in *Indicators*. Where a section lists only selected entries of a dictionary, its note says so. Some clauses have no rows: functions (§7.10), tiling patterns (§8.7.3), the shading types (§8.7.4.3) and presentations (§12.4.3-12.4.4). Per chapter, in short:


*Specification · Reader · Writer · Limitations · Notes*

<ul>
<li><details><summary>7 Syntax and file structure · 39 supported, 1 partly supported, 60 kept as data, 3 reported unsupported · 32 supported, 1 partly supported, 70 not supported ·  · </summary>
<ul>
<li><details><summary>7.3.8 Streams · 3 supported · 2 supported, 1 not supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>entry Stream /Length · supported · supported ·  · </li>
<li>entry Stream /Filter · supported · supported ·  · </li>
<li>entry Stream /DecodeParms · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.2 Hexadecimal text · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>filter ASCIIHexDecode · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.3 Base-85 text · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>filter ASCII85Decode · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.4 LZW and deflate compression · 2 supported · 1 supported, 1 not supported ·  · </summary>
<ul>
<li>filter LZWDecode · supported · not supported ·  · </li>
<li>filter FlateDecode · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.4.4 Predictors · 2 supported · 2 not supported ·  · </summary>
<ul>
<li>predictor TIFF (2) · supported · not supported ·  · </li>
<li>predictor PNG (10 to 15) · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.5 Run-length compression · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>filter RunLengthDecode · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.6 Fax image compression · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>filter CCITTFaxDecode · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.7 JBIG2 image compression · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>filter JBIG2Decode · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.8 JPEG image compression · 1 kept as data · 1 partly supported ·  · </summary>
<ul>
<li>filter DCTDecode · kept as data · partly supported · Writer: Huffman-coded baseline, extended or progressive JPEG data (SOF0 to SOF2) with 1 or 3 components is embedded as it is; arithmetic-coded, lossless and CMYK JPEG data is refused · </li>
</ul>
</details></li>
<li><details><summary>7.4.9 JPEG 2000 image compression · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>filter JPXDecode · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.4.10 Encryption filter · 1 reported unsupported · 1 not supported ·  · </summary>
<ul>
<li>filter Crypt · reported unsupported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.4 Cross-reference table · 1 supported · 1 supported ·  · </summary>
<ul>
<li>file structure xref table · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.5 Trailer · 3 supported, 2 kept as data, 1 reported unsupported · 4 supported, 2 not supported ·  · </summary>
<ul>
<li>entry Trailer /Size · supported · supported ·  · </li>
<li>entry Trailer /Prev · supported · not supported ·  · </li>
<li>entry Trailer /Root · supported · supported ·  · </li>
<li>entry Trailer /Encrypt · reported unsupported · not supported ·  · </li>
<li>entry Trailer /Info · kept as data · supported ·  · </li>
<li>entry Trailer /ID · kept as data · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.6 Incremental updates · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>file structure incremental update · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.7 Object streams · 2 supported · 2 not supported ·  · </summary>
<ul>
<li>file structure object stream · supported · not supported ·  · </li>
<li>object ObjStm · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.8 Cross-reference streams · 2 supported · 2 not supported ·  · </summary>
<ul>
<li>file structure xref stream · supported · not supported ·  · </li>
<li>object XRef · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.5.8.4 Files with both kinds of cross-reference · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>file structure hybrid file · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.6 Encryption · 1 reported unsupported · 1 not supported ·  · PDF 2.0 deprecates the RC4 based security handlers and adds AES-256</summary>
<ul>
<li>file structure encryption · reported unsupported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.7.2 Document catalog · 2 supported, 39 kept as data · 9 supported, 32 not supported ·  · PDF 2.0 adds catalog entries such as /AF and /DPartRoot</summary>
<ul>
<li>object Catalog · supported · supported ·  · </li>
<li>entry Catalog /Version · kept as data · not supported ·  · </li>
<li>entry Catalog /Extensions · kept as data · not supported ·  · </li>
<li>entry Catalog /Pages · supported · supported ·  · </li>
<li>entry Catalog /PageLabels · kept as data · supported ·  · </li>
<li>entry Catalog /Names · kept as data · supported ·  · </li>
<li>entry Catalog /Dests · kept as data · not supported ·  · </li>
<li>entry Catalog /ViewerPreferences · kept as data · not supported ·  · </li>
<li>entry Catalog /PageLayout · kept as data · not supported ·  · </li>
<li>entry Catalog /PageMode · kept as data · supported ·  · </li>
<li>entry Catalog /Outlines · kept as data · supported ·  · </li>
<li>entry Catalog /Threads · kept as data · not supported ·  · </li>
<li>entry Catalog /OpenAction · kept as data · not supported ·  · </li>
<li>entry Catalog /AA · kept as data · not supported ·  · </li>
<li>entry Catalog /URI · kept as data · not supported ·  · </li>
<li>entry Catalog /AcroForm · kept as data · not supported ·  · </li>
<li>entry Catalog /Metadata · kept as data · supported ·  · </li>
<li>entry Catalog /StructTreeRoot · kept as data · not supported ·  · </li>
<li>entry Catalog /MarkInfo · kept as data · not supported ·  · </li>
<li>entry Catalog /Lang · kept as data · not supported ·  · </li>
<li>entry Catalog /SpiderInfo · kept as data · not supported ·  · </li>
<li>entry Catalog /OutputIntents · kept as data · supported ·  · </li>
<li>entry Catalog /PieceInfo · kept as data · not supported ·  · </li>
<li>entry Catalog /OCProperties · kept as data · not supported ·  · </li>
<li>entry Catalog /Perms · kept as data · not supported ·  · </li>
<li>entry Catalog /Legal · kept as data · not supported ·  · </li>
<li>entry Catalog /Requirements · kept as data · not supported ·  · </li>
<li>entry Catalog /Collection · kept as data · not supported ·  · </li>
<li>entry Catalog /NeedsRendering · kept as data · not supported ·  · </li>
<li>value Catalog /PageMode /UseNone · kept as data · not supported ·  · </li>
<li>value Catalog /PageMode /UseOutlines · kept as data · supported ·  · </li>
<li>value Catalog /PageMode /UseThumbs · kept as data · not supported ·  · </li>
<li>value Catalog /PageMode /FullScreen · kept as data · not supported ·  · </li>
<li>value Catalog /PageMode /UseOC · kept as data · not supported ·  · </li>
<li>value Catalog /PageMode /UseAttachments · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /SinglePage · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /OneColumn · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /TwoColumnLeft · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /TwoColumnRight · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /TwoPageLeft · kept as data · not supported ·  · </li>
<li>value Catalog /PageLayout /TwoPageRight · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.7.3 Page tree · 3 supported, 1 kept as data · 3 supported, 1 not supported ·  · </summary>
<ul>
<li>object Pages · supported · supported ·  · </li>
<li>entry Pages /Kids · supported · supported ·  · </li>
<li>entry Pages /Count · kept as data · supported ·  · </li>
<li>entry Pages /Parent · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.7.3.3 Pages · 8 supported, 2 kept as data · 6 supported, 4 not supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>object Page · supported · supported ·  · </li>
<li>entry Page /Parent · supported · supported ·  · </li>
<li>entry Page /Resources · supported · supported ·  · </li>
<li>entry Page /MediaBox · supported · supported ·  · </li>
<li>entry Page /CropBox · supported · not supported ·  · </li>
<li>entry Page /Rotate · supported · not supported ·  · </li>
<li>entry Page /Contents · supported · supported ·  · </li>
<li>entry Page /Annots · supported · supported ·  · </li>
<li>entry Page /Group · kept as data · not supported ·  · </li>
<li>entry Page /UserUnit · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.7.4 Name dictionary · 1 kept as data · 1 supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>entry Names /Dests · kept as data · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.8.2 Content streams · 2 supported · 2 not supported ·  · </summary>
<ul>
<li>operator BX · supported · not supported ·  · </li>
<li>operator EX · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.8.3 Resource dictionaries · 4 supported, 4 kept as data · 3 supported, 5 not supported ·  · </summary>
<ul>
<li>entry Resources /ExtGState · supported · supported ·  · </li>
<li>entry Resources /ColorSpace · kept as data · not supported ·  · </li>
<li>entry Resources /Pattern · kept as data · not supported ·  · </li>
<li>entry Resources /Shading · supported · not supported ·  · </li>
<li>entry Resources /XObject · supported · supported ·  · </li>
<li>entry Resources /Font · supported · supported ·  · </li>
<li>entry Resources /ProcSet · kept as data · not supported ·  · </li>
<li>entry Resources /Properties · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.9.6 Name trees · 3 kept as data · 1 supported, 2 not supported ·  · </summary>
<ul>
<li>entry NameTree /Kids · kept as data · not supported ·  · </li>
<li>entry NameTree /Names · kept as data · supported ·  · </li>
<li>entry NameTree /Limits · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.9.7 Number trees · 3 kept as data · 1 supported, 2 not supported ·  · </summary>
<ul>
<li>entry NumberTree /Kids · kept as data · not supported ·  · </li>
<li>entry NumberTree /Nums · kept as data · supported ·  · </li>
<li>entry NumberTree /Limits · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>7.11 File specifications · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>object Filespec · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>Annex F Linearized files · 1 partly supported · 1 not supported ·  · </summary>
<ul>
<li>file structure linearization · partly supported · not supported · Reader: detected; the file is read as an ordinary file and the hint streams are kept as data · </li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>8 Graphics · 61 supported, 5 partly supported, 43 kept as data · 36 supported, 2 partly supported, 1 refused, 70 not supported ·  · </summary>
<ul>
<li><details><summary>8.4.4 Graphics state operators · 11 supported · 8 supported, 3 not supported ·  · </summary>
<ul>
<li>operator w · supported · supported ·  · </li>
<li>operator J · supported · supported ·  · </li>
<li>operator j · supported · supported ·  · </li>
<li>operator M · supported · not supported ·  · </li>
<li>operator d · supported · supported ·  · </li>
<li>operator ri · supported · not supported ·  · </li>
<li>operator i · supported · not supported ·  · </li>
<li>operator gs · supported · supported ·  · </li>
<li>operator q · supported · supported ·  · </li>
<li>operator Q · supported · supported ·  · </li>
<li>operator cm · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.4.5 Graphics state parameter dictionaries · 6 supported, 1 partly supported, 20 kept as data · 2 supported, 1 partly supported, 24 not supported ·  · </summary>
<ul>
<li>object ExtGState · partly supported · partly supported · Reader: only /LW, /LC, /LJ, /ML, /D and /Font are applied; the other entries are kept as data; Writer: only constant opacity, /CA and /ca · </li>
<li>entry ExtGState /LW · supported · not supported ·  · </li>
<li>entry ExtGState /LC · supported · not supported ·  · </li>
<li>entry ExtGState /LJ · supported · not supported ·  · </li>
<li>entry ExtGState /ML · supported · not supported ·  · </li>
<li>entry ExtGState /D · supported · not supported ·  · </li>
<li>entry ExtGState /RI · kept as data · not supported ·  · </li>
<li>entry ExtGState /OP · kept as data · not supported ·  · </li>
<li>entry ExtGState /op · kept as data · not supported ·  · </li>
<li>entry ExtGState /OPM · kept as data · not supported ·  · </li>
<li>entry ExtGState /Font · supported · not supported ·  · </li>
<li>entry ExtGState /BG · kept as data · not supported ·  · </li>
<li>entry ExtGState /BG2 · kept as data · not supported ·  · </li>
<li>entry ExtGState /UCR · kept as data · not supported ·  · </li>
<li>entry ExtGState /UCR2 · kept as data · not supported ·  · </li>
<li>entry ExtGState /TR · kept as data · not supported ·  · </li>
<li>entry ExtGState /TR2 · kept as data · not supported ·  · </li>
<li>entry ExtGState /HT · kept as data · not supported ·  · </li>
<li>entry ExtGState /FL · kept as data · not supported ·  · </li>
<li>entry ExtGState /SM · kept as data · not supported ·  · </li>
<li>entry ExtGState /SA · kept as data · not supported ·  · </li>
<li>entry ExtGState /BM · kept as data · not supported ·  · </li>
<li>entry ExtGState /SMask · kept as data · not supported ·  · </li>
<li>entry ExtGState /CA · kept as data · supported ·  · </li>
<li>entry ExtGState /ca · kept as data · supported ·  · </li>
<li>entry ExtGState /AIS · kept as data · not supported ·  · </li>
<li>entry ExtGState /TK · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.5.2 Path construction · 7 supported · 5 supported, 2 not supported ·  · </summary>
<ul>
<li>operator m · supported · supported ·  · </li>
<li>operator l · supported · supported ·  · </li>
<li>operator c · supported · supported ·  · </li>
<li>operator v · supported · not supported ·  · </li>
<li>operator y · supported · not supported ·  · </li>
<li>operator h · supported · supported ·  · </li>
<li>operator re · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.5.3 Path painting · 10 supported · 4 supported, 6 not supported ·  · </summary>
<ul>
<li>operator S · supported · supported ·  · </li>
<li>operator s · supported · not supported ·  · </li>
<li>operator f · supported · supported ·  · </li>
<li>operator F · supported · not supported ·  · </li>
<li>operator f* · supported · supported ·  · </li>
<li>operator B · supported · not supported ·  · </li>
<li>operator B* · supported · not supported ·  · </li>
<li>operator b · supported · not supported ·  · </li>
<li>operator b* · supported · not supported ·  · </li>
<li>operator n · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.5.4 Clipping · 2 supported · 2 supported ·  · </summary>
<ul>
<li>operator W · supported · supported ·  · </li>
<li>operator W* · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.6.4 Device colour spaces · 3 supported · 1 supported, 1 partly supported, 1 refused ·  · </summary>
<ul>
<li>colour space DeviceGray · supported · partly supported · Writer: only for gray JPEG images and soft masks · </li>
<li>colour space DeviceRGB · supported · supported ·  · </li>
<li>colour space DeviceCMYK · supported · refused ·  · </li>
</ul>
</details></li>
<li><details><summary>8.6.5 CIE-based colour spaces · 6 kept as data · 1 supported, 5 not supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>colour space CalGray · kept as data · not supported ·  · </li>
<li>colour space CalRGB · kept as data · not supported ·  · </li>
<li>colour space Lab · kept as data · not supported ·  · </li>
<li>colour space ICCBased · kept as data · not supported ·  · </li>
<li>entry ICCProfile /N · kept as data · supported ·  · </li>
<li>entry ICCProfile /Alternate · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.6.6 Special colour spaces · 4 kept as data · 4 not supported ·  · </summary>
<ul>
<li>colour space Indexed · kept as data · not supported ·  · </li>
<li>colour space Pattern · kept as data · not supported ·  · </li>
<li>colour space Separation · kept as data · not supported ·  · </li>
<li>colour space DeviceN · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.6.8 Colour operators · 10 supported, 2 partly supported · 2 supported, 10 not supported ·  · </summary>
<ul>
<li>operator CS · partly supported · not supported · Reader: a colour space named through the resources is not resolved: its initial colour is that of DeviceGray · </li>
<li>operator cs · partly supported · not supported · Reader: a colour space named through the resources is not resolved: its initial colour is that of DeviceGray · </li>
<li>operator SC · supported · not supported ·  · </li>
<li>operator SCN · supported · not supported ·  · </li>
<li>operator sc · supported · not supported ·  · </li>
<li>operator scn · supported · not supported ·  · </li>
<li>operator G · supported · not supported ·  · </li>
<li>operator g · supported · not supported ·  · </li>
<li>operator RG · supported · supported ·  · </li>
<li>operator rg · supported · supported ·  · </li>
<li>operator K · supported · not supported ·  · </li>
<li>operator k · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.7 Patterns · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>object Pattern · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.7.4.2 Shading operator · 1 supported · 1 not supported ·  · </summary>
<ul>
<li>operator sh · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.8 External objects · 2 supported, 2 partly supported, 1 kept as data · 4 supported, 1 not supported ·  · PDF 2.0 removes PostScript XObjects</summary>
<ul>
<li>operator Do · partly supported · supported · Reader: forms nest at most 10 levels deep; deeper ones are a finding · </li>
<li>object XObject · supported · supported ·  · </li>
<li>object XObject Image · supported · supported ·  · </li>
<li>object XObject Form · partly supported · supported · Reader: forms nest at most 10 levels deep; deeper ones are a finding · </li>
<li>object XObject PS · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.9.5 Image dictionaries · 1 supported, 7 kept as data · 5 supported, 3 not supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>entry XObject /Width · kept as data · supported ·  · </li>
<li>entry XObject /Height · kept as data · supported ·  · </li>
<li>entry XObject /ColorSpace · kept as data · supported ·  · </li>
<li>entry XObject /BitsPerComponent · kept as data · supported ·  · </li>
<li>entry XObject /Intent · kept as data · not supported ·  · </li>
<li>entry XObject /Decode · kept as data · not supported ·  · </li>
<li>entry XObject /Interpolate · kept as data · not supported ·  · </li>
<li>entry XObject /SMask · supported · supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.9.6 Masked images · 2 supported · 2 not supported ·  · </summary>
<ul>
<li>entry XObject /ImageMask · supported · not supported ·  · </li>
<li>entry XObject /Mask · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.9.7 Inline images · 3 supported · 3 not supported ·  · </summary>
<ul>
<li>operator BI · supported · not supported ·  · </li>
<li>operator ID · supported · not supported ·  · </li>
<li>operator EI · supported · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.10 Form XObjects · 3 supported, 1 kept as data · 2 supported, 2 not supported ·  · selected entries; the other entries of the clause are not in the catalog</summary>
<ul>
<li>entry XObject /BBox · supported · supported ·  · </li>
<li>entry XObject /Matrix · supported · not supported ·  · </li>
<li>entry XObject /Resources · supported · supported ·  · </li>
<li>entry XObject /Group · kept as data · not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>8.11 Optional content · 3 kept as data · 3 not supported ·  · </summary>
<ul>
<li>object OCG · kept as data · not supported ·  · </li>
</ul>
</details></li>
</ul>
</details></li>
<li><details><summary>9 Text and fonts · 38 supported, 6 partly supported, 26 kept as data, 1 not supported · 32 supported, 2 partly supported, 5 refused, 32 not supported ·  · </summary>
<ul>
<li>9.3 Text state · 7 supported · 1 supported, 6 not supported ·  · </li>
<li>9.4 Text objects · 2 supported · 2 supported ·  · </li>
<li>9.4.2 Text positioning · 4 supported · 1 supported, 3 not supported ·  · </li>
<li>9.4.3 Text showing · 4 supported · 2 supported, 2 not supported ·  · </li>
<li>9.6 Simple fonts · 6 supported, 1 kept as data · 4 supported, 3 not supported ·  · </li>
<li>9.6.2 Type 1 fonts · 2 partly supported · 2 refused ·  · PDF 2.0 deprecates using the standard 14 fonts without embedding them</li>
<li>9.6.3 TrueType fonts · 1 partly supported · 1 not supported ·  · </li>
<li>9.6.5 Type 3 fonts · 1 supported, 1 partly supported, 3 kept as data · 5 not supported ·  · selected entries; the other entries of the clause are not in the catalog</li>
<li>9.6.6 Character encoding · 5 supported, 1 not supported · 6 not supported ·  · </li>
<li>9.7 Composite fonts · 1 supported, 1 partly supported, 4 kept as data · 5 supported, 1 partly supported ·  · </li>
<li>9.7.4 CIDFonts · 4 supported, 4 kept as data · 4 supported, 1 partly supported, 1 refused, 2 not supported ·  · </li>
<li>9.7.5 CMaps · 1 supported, 1 partly supported · 1 supported, 1 not supported ·  · </li>
<li>9.8 Font descriptors · 2 supported, 8 kept as data · 9 supported, 1 not supported ·  · selected entries; the other entries of the clause are not in the catalog</li>
<li>9.9 Embedded font programs · 6 kept as data · 2 supported, 2 refused, 2 not supported ·  · </li>
<li>9.10.3 Mapping to Unicode · 1 supported · 1 supported ·  · </li>
</ul>
</details></li>
<li><details><summary>10 Rendering · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>10 Rendering parameters · 1 kept as data · 1 not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>11 Transparency · 1 partly supported, 1 kept as data · 1 partly supported, 1 not supported ·  · </summary>
<ul>
<li>11 Transparency · 1 partly supported, 1 kept as data · 1 partly supported, 1 not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>12 Interactive features · 4 supported, 1 partly supported, 106 kept as data · 28 supported, 83 not supported ·  · </summary>
<ul>
<li>12.2 Viewer preferences · 10 kept as data · 10 not supported ·  · selected entries; the other entries of the clause are not in the catalog</li>
<li>12.3.2 Destinations · 8 kept as data · 1 supported, 7 not supported ·  · </li>
<li>12.3.3 Document outline · 16 kept as data · 12 supported, 4 not supported ·  · </li>
<li>12.4.2 Page labels · 8 kept as data · 5 supported, 3 not supported ·  · </li>
<li>12.5 Annotations · 4 supported, 1 partly supported, 8 kept as data · 4 supported, 9 not supported ·  · selected entries; the other entries of the clause are not in the catalog</li>
<li>12.5.6 Annotation types · 26 kept as data · 1 supported, 25 not supported ·  · PDF 2.0 adds Projection and RichMedia annotations and deprecates Sound and Movie annotations</li>
<li>12.5.6.5 Link annotations · 6 kept as data · 2 supported, 4 not supported ·  · </li>
<li>12.6 Actions · 3 kept as data · 2 supported, 1 not supported ·  · selected entries; the other entries of the clause are not in the catalog</li>
<li>12.6.4 Action types · 18 kept as data · 1 supported, 17 not supported ·  · PDF 2.0 adds GoToDp and RichMediaExecute actions and deprecates Sound and Movie actions</li>
<li>12.7 Interactive forms · 1 kept as data · 1 not supported ·  · </li>
<li>12.8 Digital signatures · 2 kept as data · 2 not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>13 Multimedia · 1 kept as data · 1 not supported ·  · </summary>
<ul>
<li>13 Multimedia · 1 kept as data · 1 not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>14 Document interchange · 5 supported, 23 kept as data · 14 supported, 14 not supported ·  · </summary>
<ul>
<li>14.3.2 Metadata streams · 2 kept as data · 2 supported ·  · </li>
<li>14.3.3 Document information dictionary · 9 kept as data · 6 supported, 3 not supported ·  · PDF 2.0 deprecates the document information dictionary except /CreationDate and /ModDate</li>
<li>14.6 Marked content · 5 supported · 5 not supported ·  · </li>
<li>14.7 Logical structure · 2 kept as data · 2 not supported ·  · </li>
<li>14.11.2 Page boundaries · 3 kept as data · 3 not supported ·  · </li>
<li>14.11.5 Output intents · 7 kept as data · 6 supported, 1 not supported ·  · </li>
</ul>
</details></li>
<li><details><summary>PDF/A Archiving (ISO 19005-2) · 1 kept as data · 1 partly supported ·  · </summary>
<ul>
<li>ISO 19005-2 PDF/A-2, level B · 1 kept as data · 1 partly supported ·  · </li>
</ul>
</details></li>
</ul>

*Not all nodes are shown.*


## 7 Syntax and file structure
The reader decodes the hexadecimal, base-85, LZW, Flate and run-length filters, with the TIFF and PNG predictors. The data of the image filters stays encoded, and `/Crypt` is reported. It reads cross-reference tables and streams, object streams, incremental updates and hybrid files; it recognises a linearized file but reads it as an ordinary one, and reports encryption ([`finishScan`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiScanner.class.st#L334)). The writer writes one revision with a cross-reference table ([`writeXref`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwFileWriter.class.st#L187)), Flate and DCT streams, and no object streams or encryption.

## 8 Graphics
The reader knows every graphics operator; forms nest at most 10 levels ([`maximumFormDepth`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiBlockBuilder.class.st#L20)). It interprets the device colour spaces; every other colour space, the CIE-based ones included, is kept as data, since the reader does not look up a colour space by its resource name ([`setColorSpace:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentInterpreter.class.st#L189)): after `cs` or `CS` with such a name, the initial colour is that of DeviceGray, so these two operators are partly supported. The `/ColorSpace` and `/Pattern` entries of a resource dictionary are kept as data: the reader has accessors for them, but nothing sends these. Of a graphics state dictionary it applies the line width, cap, join, miter limit, dash pattern and font, and keeps the other entries as data ([`applyExtGState:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiContentInterpreter.class.st#L40)). The reader does not decode the samples of an image: its width, height, colour space and bits per component are only shown ([`summaryItems`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiImageXObject.class.st#L78)), so they are kept as data; whether it is masked is used to attribute what mutool draws. The writer draws with a subset of the operators (the view *Operators* lists them), in DeviceRGB, and in DeviceGray for gray JPEG images and soft masks; a CMYK JPEG is refused ([`frameAt:in:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwJpegImage.class.st#L33)). Its graphics state dictionaries hold constant opacity only ([`GtPdfwExtGState`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwExtGState.class.st)).

## 9 Text and fonts
The reader reads simple and composite fonts, with the base encodings WinAnsiEncoding and MacRomanEncoding ([`baseEncodings`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiTextEncodings.class.st#L12)); a composite font with a predefined CMap other than Identity-H or Identity-V is read as 2-byte codes, with a finding ([`setEncoding:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiType0Font.class.st#L130)). Identity-V codes are decoded as with Identity-H, but vertical writing is not interpreted: glyphs advance horizontally and `/W2` and `/DW2` are not read ([`advanceText:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiGraphicsState.class.st#L54)). The reader does not read font programs, so it does not know the built-in encoding of a simple font: it takes it to be StandardEncoding for a Type 1 font other than Symbol and ZapfDingbats, and unknown for those two and for TrueType fonts; text comes only from `/Encoding`, `/Differences` and `/ToUnicode` ([`defaultBaseEncodingName`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiSimpleFont.class.st#L25)). Of a Type 3 font it uses the widths, but it does not parse the glyph procedures, so `d0` and `d1` are kept as data ([`contentSources`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiPage.class.st#L54)). The writer embeds TrueType fonts as Type0 fonts with a CIDFontType2 descendant, Identity-H encoding and a ToUnicode map. Type 1 fonts, fonts with CFF outlines and font collections are refused ([`checkSfntVersion`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwTrueTypeFile.class.st#L99)), and so are fonts that forbid embedding ([`checkEmbedding`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwTrueTypeFile.class.st#L90)); a character the font has no glyph for is drawn as `.notdef`, with a problem.

## 10 Rendering, 11 Transparency, 13 Multimedia
These chapters are one row each. Rendering parameters and multimedia are kept as data by the reader and not written. Of transparency, the writer writes constant opacity and soft-masked images; the reader notes whether an image has a soft mask ([`isMasked`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiImageXObject.class.st#L71)) and keeps transparency groups as data.

## 12 Interactive features
The writer writes link annotations ([`GtPdfwLinkAnnotation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwLinkAnnotation.class.st)) with URI actions or destinations, XYZ destinations and named destinations, outlines, and page labels in decimal and lower-case roman style ([`GtPdfwPageLabel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPageLabel.class.st)); it writes no viewer preferences and no page layout. The reader models the annotations of a page with their rectangle, flags and appearance, and keeps the entries specific to a subtype as data ([`GtPdfiAnnotation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiAnnotation.class.st)); it interprets their appearance streams as content ([`f5AppearanceContents`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiContentExamples.class.st#L259)). It keeps outlines, actions, destinations, page labels and interactive forms, widget annotations included, as data.

## 14 Document interchange and PDF/A-2b
The writer writes the document information dictionary, XMP metadata and, for PDF/A-2b ([`GtPdfwPdfA2b`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwPdfA2b.class.st)), an sRGB output intent. No PDF/A validator runs in the examples: the PDF/A-2b output is checked by the assertions of its own examples and by reading it back with the reader. The reader knows the marked-content operators and keeps their property lists (`/Properties` of the resources), the logical structure and the metadata as data; the view *PDF features* of a document finds the PDF/A part and level in the metadata.

## What the statuses mean
Each feature has one status per side, a [`GtPdfsSupportStatus`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsSupportStatus.class.st) that names every method it comes from:
- *supported* ([`GtPdfsSupported`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsSupported.class.st)): on the reader side, the classes that model the feature interpret it (the reader does not render: pictures of pages come from the mutool backend); on the writer side, the writer writes it;
- *partly supported* ([`GtPdfsPartlySupported`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsPartlySupported.class.st)): supported with limitations, each a short text with the methods that set the limit ([`GtPdfsLimitation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsLimitation.class.st)); only real gaps are limitations, not the rules of the standard;
- *kept as data* ([`GtPdfsKeptAsData`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsKeptAsData.class.st)): the reader reads it and shows it as objects, without interpreting it;
- *reported unsupported* ([`GtPdfsReportedUnsupported`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReportedUnsupported.class.st)): the reader reports it with a finding;
- *refused* ([`GtPdfsRefused`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsRefused.class.st)): the writer refuses it with an error;
- *not supported* ([`GtPdfsNotSupported`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsNotSupported.class.st)): the code does not handle it.

The reader side ([`GtPdfsReaderSupport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st)): an operator is supported when it is in [`vocabulary`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiOperator.class.st#L79), a filter when its class in [`namedFilterClasses`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiStreamFilter.class.st#L22) decodes, a predictor when [`forParameters:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiPredictor.class.st#L12) has one. A name of a type (a subtype, a key, a value, a colour space) is supported when the classes or methods that model the type read it ([`typeModels`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L72)); [`GtPdfsLiteralFlow`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsLiteralFlow.class.st) follows the string literals to the dictionary lookups and name comparisons. Only a method whose selector GtPdfi-Model sends outside its views and the summaries they show counts: an accessor that only these send, kept for inspection, reads the name as data ([`removeUnsentMethodsFrom:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L314)). This rule follows selectors and looks at the direct senders only, so the entries of an image, whose accessors share their selectors with other objects, and the property lists of marked content, resolved only for a view through two methods that send each other, are declared as read only to be shown ([`declareEntriesReadOnlyToBeShown`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L140)). Diff, dump and view code does not count: the classes that read keys without interpreting a type are declared as not models ([`nonModelClasses`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L19)). A value also needs its key read in the same method, or a registry of the reader that has it ([`registeredValues`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L50)). A type without a model is kept as data.

The writer side ([`GtPdfsWriterSupport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st)): the literals that reach [`writeOperator:operands:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwContentTarget.class.st#L406) are the operators it writes, those that reach `GtPdfwName named:` the names, those that reach `at:put:` the keys. As on the reader side, a key or a value of a type counts as written only where the classes or methods that write the dictionaries of that type write it ([`typeModels`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L40)); a value also needs its key written in the same method. A method that writes a dictionary and the dictionary nested in it writes the keys of both types: the keys found for a type whose catalog entries do not include them are declared ([`keysWrittenOutsideTheCatalog`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L19)), and the one such key that is a catalog entry of the wrong type is declared not supported ([`declareKeysOfNestedDictionaries`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L101)). The census check below checks the writer in both directions.

Where nothing can be derived, such as the file structure and the refusals, a status is declared with the code that decides it ([`reader`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L203), [`writer`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L159)), and so are the limitations ([`reader`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsReaderSupport.class.st#L154), [`writer`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L109)). An area is partly supported when one of its indicator features is ([`statusOfArea:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsSideSupport.class.st#L149)).

## Features of a document
The same catalog says which features a file uses. [`GtPdfsDocumentUsage`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsDocumentUsage.class.st) collects, once per document, the operators of its pages and of the forms and appearances they draw, its inline images, the types and subtypes of its objects (given by `/Type` or implied by the key that leads to them, see [`GtPdfsObjectWalk`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsObjectWalk.class.st)), the keys and name values per type, its filters, predictors, colour spaces, destinations, the facts of its file structure and its PDF/A conformance from the XMP metadata. Every read document shows the features it uses, with their status, in its view *PDF features*. Below, a file written as PDF/A-2b: among its rows, `conformance PDF/A-2b` comes from its metadata, and the writer column says how GtPdfw supports it.


| Section | Feature | Reader | Writer |
| --- | --- | --- | --- |
| 7.3.8 | entry Stream /Length | supported | supported |
| 7.3.8 | entry Stream /Filter | supported | supported |
| 7.4.4 | filter FlateDecode | supported | supported |
| 7.5.4 | file structure xref table | supported | supported |
| 7.5.5 | entry Trailer /Size | supported | supported |
| 7.5.5 | entry Trailer /Root | supported | supported |
| 7.5.5 | entry Trailer /ID | kept as data | supported |
| 7.7.2 | object Catalog | supported | supported |
| 7.7.2 | entry Catalog /Pages | supported | supported |
| 7.7.2 | entry Catalog /Metadata | kept as data | supported |
| 7.7.2 | entry Catalog /OutputIntents | kept as data | supported |
| 7.7.3 | object Pages | supported | supported |
| 7.7.3 | entry Pages /Kids | supported | supported |
| 7.7.3 | entry Pages /Count | kept as data | supported |
| 7.7.3.3 | object Page | supported | supported |
| 7.7.3.3 | entry Page /Parent | supported | supported |
| 7.7.3.3 | entry Page /Resources | supported | supported |
| 7.7.3.3 | entry Page /MediaBox | supported | supported |
| 7.7.3.3 | entry Page /Contents | supported | supported |
| 8.6.5 | entry ICCProfile /N | kept as data | supported |
| 14.3.2 | object Metadata | kept as data | supported |
| 14.3.2 | object Metadata XML | kept as data | supported |
| 14.11.5 | object OutputIntent | kept as data | supported |
| 14.11.5 | object OutputIntent GTS\_PDFA1 | kept as data | supported |
| 14.11.5 | entry OutputIntent /OutputConditionIdentifier | kept as data | supported |
| 14.11.5 | entry OutputIntent /RegistryName | kept as data | supported |
| 14.11.5 | entry OutputIntent /Info | kept as data | supported |
| 14.11.5 | entry OutputIntent /DestOutputProfile | kept as data | supported |
| ISO 19005-2 | conformance PDF/A-2b | kept as data | partly supported |


## How it is tested: the census
[`GtPdfsCensus`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsCensus.class.st) runs every example of GtPdfi-Examples and GtPdfw-Examples that the example runner runs, and records the files the writer finishes, the documents the reader reads and the checks the oracle performs ([`GtPdfwCurrentFileRecorder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Model/GtPdfwCurrentFileRecorder.class.st), [`GtPdfiCurrentDocumentRecorder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiCurrentDocumentRecorder.class.st)). After each example it reads every recorded file again with GtPdfi and keeps the features the file uses, not the bytes. For each feature and side ([`GtPdfsEvidence`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsEvidence.class.st)) it lists the examples that exercise it, most focused first: the examples whose files use the fewest catalog features come first, so the first ones are about that feature. It then sorts them by the kind of evidence they give ([`GtPdfsEvidenceLevel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsEvidenceLevel.class.st)). A check level ([`GtPdfsCheckLevel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsCheckLevel.class.st)) is made of checks ([`GtPdfsCheck`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsCheck.class.st)): a file gives it to a feature only when one of its checks verifies the feature in that file and that check passed on the file. Every other feature of the same file is exercised, not checked:
- *exercised*: a file the example wrote (writer) or a document it read (reader) uses the feature;
- *read back by GtPdfi* (writer): GtPdfi read the bytes of that file during the example; this is not a check, since the reader may keep the feature as data;
- *checked by the oracle* (writer, [`GtPdfsCheckedByOracleLevel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsCheckedByOracleLevel.class.st)): the oracle ([`GtPdfwOracle`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfw-Examples/GtPdfwOracle.class.st)) ran one of its checks 1 to 4 on the bytes of the file during the example, and the check passed. Each counts only for what it verifies: check 1 (GtPdfi reads the file without findings) the file structure, the decoding filters and `Stream /Length` and `/Filter`; check 2 (the page count) what GtPdfi reads to find the pages, `Trailer /Root`, `Catalog /Pages` and `Pages /Kids`; check 3 the content operators; check 4 the fonts with their encoding, descendant fonts and ToUnicode map. Checks 3 and 4 compare only the recorded pages and their forms, so they count only when every page of the file is recorded; without a recorded page, as in a streaming run, they do not run ([`unrecordedPagesGiveNoOperatorCredit`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L126)). A check that fails on purpose gives no credit ([`failedCheckGivesNoCredit`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L39));
- *checked by mutool* (writer, [`GtPdfsCheckedByMutoolLevel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsCheckedByMutoolLevel.class.st)): oracle check 5 ran on every page of the file and passed: mutool read it without repair, messages or findings, and attributed every unit it draws to an operation. It verifies the file structure, the decoding filters, the operators mutool reports for the page contents, and the XObjects and fonts drawn. Reading a file with the mutool backend without check 5 is not a check;
- *compared with mutool* (reader, [`GtPdfsComparedWithMutoolLevel`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsComparedWithMutoolLevel.class.st)): the document was read with a mutool dump whose pages were all read, and the comparison found no mismatch. It verifies the file structure (the object numbers and which objects are streams) and the operators mutool reports for the page contents themselves; an operator found only in a form or an annotation appearance is not compared. Mutool reports no `BI`, `ID`, `EI`, double quote operator or `gs`, and a `Do` only for images, so these are not compared, nor are fonts, colour spaces, graphics states or annotations;
- *with findings*: GtPdfi found problems in a file that uses the feature;
- *shows the refusal* (writer): a refused input writes no file, so the examples that show a refusal are declared ([`declareRefusalExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Model/GtPdfsWriterSupport.class.st#L144)).

Many examples also compare their output with expected bytes or objects; the census does not see these assertions. The census takes about 13 minutes, so it does not run with the page. Evaluate the snippet below and inspect the result: its views *Summary*, *Reader evidence* and *Writer evidence* (one column per kind of evidence; a chapter or section row counts its features with at least one such example), *Weakly tested* (the supported features no check verifies) and *Examples*. Before the census runs, these views say so.

```smalltalk
GtPdfsCensus gt4pdf run
```

## Keeping it up to date
The examples of GtPdfs-Examples fail when the catalog and the code drift apart. They run with the other examples:
- [`catalogHasEveryReaderOperator`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L44) and [`catalogHasEveryNamedFilter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L27): every operator of the reader vocabulary and every named filter is in the catalog, and the only operators the vocabulary lacks are `ID` and `EI`, which the tokenizer reads as part of `BI`;
- [`featuresAreUnique`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L92) and [`sectionNumbersAreWellFormed`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L215): no feature twice, section numbers well formed, one title per number;
- [`readerDerivation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L138) and [`writerDerivation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L287): statuses the rules must derive; the catalog knows every operator and name the writer writes, and every key as an entry of the type whose model writes it, except the declared keys written for another type;
- [`typeModelsAreComplete`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L264): every method that reads (reader) or writes (writer) a key of the catalog is in a type model or declared as not a model, so a new reading or writing method fails until it is classified, and every type model is a type of the catalog;
- [`codeReferencesExist`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L63), [`declaredKeysAreInTheCatalog`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L77), [`limitationsShow`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L101) and [`refusalsHaveExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L192): every class, method and example a status, a limitation, a type model or a refusal names exists, every declaration belongs to a feature of the catalog, every declared limitation shows on a partly supported feature, and every refused feature names the examples that show the refusal;
- [`failedCheckGivesNoCredit`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L39) and [`unrecordedPagesGiveNoOperatorCredit`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L126): an oracle check that fails, or that compared nothing, gives no credit, while the checks that passed on the same file do;
- [`documentationResolves`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsDocumentationExamples.class.st#L42): every code annotation and example snippet of this documentation and of the database gt4pdf Spec resolves to code, and every page link to a page;
- [`specFilesAreUpToDate`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsInstructionsExportExamples.class.st#L60): the instruction files of the spec are those that a fresh export of the database gt4pdf Spec builds ([`GtPdfsInstructionsExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsInstructionsExport.class.st)).

The census check [`censusCheck`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L12) is slow, so it is marked `<noTest>`; run it on demand. It fails when an example fails, when a feature the writer is found to support is written by no example, when an example writes a feature the writer is not found to support, when a refusal is shown by no example, or when the features the reader is found to support but no example document contains differ from the known reader test gaps ([`knownReaderTestGaps`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsCensusExamples.class.st#L71)). It does not check the reader in the other direction: a reader status that is wrongly supported for a feature the examples contain is not found by the census, only by reading the code; [`readerDerivation`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsSpecificationExamples.class.st#L138) pins such cases.

