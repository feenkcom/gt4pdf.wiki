Each showcase in one paragraph, with the view that tells most about it: for the content changes, the side-by-side diff of the first page; for the technical changes, the view where the difference is easiest to see. Every view is live: opening this page builds all sixteen pairs, which needs mutool and takes a few seconds.

## Content changes

**[Showcase 01: Signature replaced](Showcase-01-Signature-replaced)** The signature image of a letter is swapped for another signer's, and the `cm` that places it scales it differently.

![GtPdfiShowcaseExamples>>#signatureReplacedPageDiff](images/Showcases-at-a-glance-1.png)

**[Showcase 02: Typographic apostrophe](Showcase-02-Typographic-apostrophe)** Straight apostrophes become typographic ones in a justified French text: the kerned words get narrower, and the words after them on the line shift slightly.

![GtPdfiShowcaseExamples>>#typographicApostrophePageDiff](images/Showcases-at-a-glance-2.png)

**[Showcase 03: No-break space](Showcase-03-No-break-space)** A no-break space typed as an ordinary space splits a German section reference (§ 12) into two words, and the rest of its justified line shifts.

![GtPdfiShowcaseExamples>>#noBreakSpacePageDiff](images/Showcases-at-a-glance-3.png)

**[Showcase 04: Typo fixed](Showcase-04-Typo-fixed)** One misspelt word is corrected; a single text operation changes and nothing else moves.

![GtPdfiShowcaseExamples>>#typoFixPageDiff](images/Showcases-at-a-glance-4.png)

**[Showcase 05: Statement figures updated](Showcase-05-Statement-figures-updated)** A monthly statement is filled with the next month's dates and amounts; amounts that gain a digit move to stay right-aligned.

![GtPdfiShowcaseExamples>>#statementFiguresPageDiff](images/Showcases-at-a-glance-5.png)

**[Showcase 06: Paragraph inserted, text flows to a new page](Showcase-06-Paragraph-inserted-text-flows-to-a-new-page)** A paragraph added in the middle pushes the following ones down and the last one onto a new second page.

![GtPdfiShowcaseExamples>>#paragraphNewPagePageDiff](images/Showcases-at-a-glance-6.png)

**[Showcase 07: List item removed and renumbered](Showcase-07-List-item-removed-and-renumbered)** A checklist loses one item; the items after it are renumbered and move up one line.

![GtPdfiShowcaseExamples>>#listItemRemovedPageDiff](images/Showcases-at-a-glance-7.png)

**[Showcase 08: Rebranding](Showcase-08-Rebranding)** A new logo, a new heading colour and a new heading font, while the body text stays the same.

![GtPdfiShowcaseExamples>>#rebrandingPageDiff](images/Showcases-at-a-glance-8.png)

**[Showcase 09: Address block moved](Showcase-09-Address-block-moved)** The recipient's address moves into the envelope window, and the footer is now drawn first without looking any different.

![GtPdfiShowcaseExamples>>#addressMovedPageDiff](images/Showcases-at-a-glance-9.png)

## Technical changes

**[Showcase 10: Re-saved: compressed, with object streams](Showcase-10-Re-saved-compressed-with-object-streams)** Another tool saves the same page compressed, with an object stream and an xref stream: nothing changes on the page, much changes in the file.


| Path | Change | A | B |
| --- | --- | --- | --- |
| trailer/DecodeParms | added | absent | \<\< /Predictor 12 /Columns 4 \>\> |
| trailer/Filter | added | absent | /FlateDecode |
| trailer/Index | added | absent | \[0 10\] |
| trailer/Length | added | absent | 41 |
| trailer/Size | changed | 8 | 10 |
| trailer/Type | added | absent | /XRef |
| trailer/W | added | absent | \[1 2 1\] |


**[Showcase 11: Kerning: Tj → TJ](Showcase-11-Kerning-Tj-TJ)** A library upgrade replaces each line's `Tj` by a kerned `TJ`; letter pairs move closer by fractions of a point.

![GtPdfiShowcaseExamples>>#kerningTjPageDiff](images/Showcases-at-a-glance-10.png)

**[Showcase 12: Full font vs subset](Showcase-12-Full-font-vs-subset)** The same text in a fully embedded TrueType font and in a Type0 subset: identical pages, other bytes for every string.

![GtPdfiShowcaseExamples>>#fontSubsetChangedText](images/Showcases-at-a-glance-11.png)

**[Showcase 13: Number precision: 2 vs 4 decimals](Showcase-13-Number-precision-2-vs-4-decimals)** The same page written with two and with four decimals: text moves by a few thousandths of a point.


| Name | A | B | Δ | Meaning |
| --- | --- | --- | --- | --- |
| tx | 112.48 | 112.485 | 0.005 | horizontal offset from the start of the current line (text space) |
| ty | 540 | 540 | 0 | vertical offset from the start of the current line (text space, upwards) |


**[Showcase 14: Only metadata differs](Showcase-14-Only-metadata-differs)** Two exports of one page differ only in producer, dates, identifier and XMP packet; the noise rules hide nearly all of it.


| Not reported | Rule |
| --- | --- |
| the trailer /ID | GtPdfiTrailerIdNoiseRule |
| /CreationDate of the Info dictionary | GtPdfiInfoEntryNoiseRule |
| /ModDate of the Info dictionary | GtPdfiInfoEntryNoiseRule |
| /Producer of the Info dictionary | GtPdfiInfoEntryNoiseRule |
| /Creator of the Info dictionary | GtPdfiInfoEntryNoiseRule |
| the content of /Type /Metadata streams | GtPdfiMetadataContentNoiseRule |


**[Showcase 15: Colour space of black text](Showcase-15-Colour-space-of-black-text)** Black is set in DeviceRGB in A and in DeviceGray and ICCBased colour spaces in B, so the colour operations are replaced.


| Change | Category | A | B |
| --- | --- | --- | --- |
| deleted | colour deleted | 1: 0 0 0 rg | none |
| inserted | colour inserted | none | 1: /CS0 cs |
| inserted | colour inserted | none | 2: 0 0 0 sc |
| deleted | colour deleted | 8: 0 0 0 rg | none |
| inserted | colour inserted | none | 9: 0 g |
| deleted | colour deleted | 19: 0 0 0 rg | none |
| inserted | colour inserted | none | 20: 0 g |
| deleted | colour deleted | 30: 0 0 0 RG | none |
| inserted | colour inserted | none | 31: 0 G |
| deleted | colour deleted | 37: 0 0 0 rg | none |
| inserted | colour inserted | none | 38: 0 g |


**[Showcase 16: Another writer](Showcase-16-Another-writer)** Another PDF writer lays out the same notice: nearly every operation differs, yet the pages look alike.

![GtPdfiShowcaseExamples>>#otherWriterPageDiff](images/Showcases-at-a-glance-12.png)

