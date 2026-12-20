## The effective object table
With a backend, the document has one object for each object the backend reports: its value comes from the backend, its byte range, revision and location from the scan. An object known to only one of the two readings, or a stream in one and not in the other, gets a finding. A reference resolves in the table of the object that holds it, so every reference in a view opens the object it names.

## Pages
The pages are those of the backend, in its order; without a backend they come from a walk of the page tree. Resources, media box, crop box and rotation are inherited from the nearest ancestor in the tree that defines them, and a page knows which node supplied its resources. Fixture f5 has one page that draws a form XObject and carries a widget annotation; its object tree opens from the trailer.


<table>
<tr><th width="196">Key</th><th width="90">Kind</th><th width="260">Value</th></tr>
<tr><td colspan="3"><table align="right"><tr><td width="160" valign="top">/Size</td><td width="90" valign="top">integer</td><td width="246" valign="top">9</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="160" valign="top"><b>/Root</b></td><td width="90" valign="top">reference</td><td width="246" valign="top">1 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="146" valign="top">/Type</td><td width="90" valign="top">name</td><td width="232" valign="top">/Catalog</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="146" valign="top"><b>/Pages</b></td><td width="90" valign="top">reference</td><td width="232" valign="top">2 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="132" valign="top">/Type</td><td width="90" valign="top">name</td><td width="218" valign="top">/Pages</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="132" valign="top"><b>/Kids</b></td><td width="90" valign="top">array</td><td width="218" valign="top">[3 0 R]</td></tr></table></summary><table align="right"><tr><td colspan="3"><details><summary><table align="right"><tr><td width="118" valign="top"><b>[0]</b></td><td width="90" valign="top">reference</td><td width="204" valign="top">3 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="104" valign="top">/Type</td><td width="90" valign="top">name</td><td width="190" valign="top">/Page</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/Parent</b></td><td width="90" valign="top">reference</td><td width="190" valign="top">2 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/Type</td><td width="90" valign="top">name</td><td width="176" valign="top">/Pages</td></tr><tr><td width="90" valign="top">/Kids</td><td width="90" valign="top">array</td><td width="176" valign="top">[3 0 R]</td></tr><tr><td width="90" valign="top">/Count</td><td width="90" valign="top">integer</td><td width="176" valign="top">1</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/MediaBox</b></td><td width="90" valign="top">array</td><td width="190" valign="top">[0 0 200 200]</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">[0]</td><td width="90" valign="top">integer</td><td width="176" valign="top">0</td></tr><tr><td width="90" valign="top">[1]</td><td width="90" valign="top">integer</td><td width="176" valign="top">0</td></tr><tr><td width="90" valign="top">[2]</td><td width="90" valign="top">integer</td><td width="176" valign="top">200</td></tr><tr><td width="90" valign="top">[3]</td><td width="90" valign="top">integer</td><td width="176" valign="top">200</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/Resources</b></td><td width="90" valign="top">dictionary</td><td width="190" valign="top">&lt;&lt; /XObject &lt;&lt; /Fm1 6 0 R &gt;&gt; &gt;&gt;</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/XObject</td><td width="90" valign="top">dictionary</td><td width="176" valign="top">&lt;&lt; /Fm1 6 0 R &gt;&gt;</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/Contents</b></td><td width="90" valign="top">reference</td><td width="190" valign="top">4 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/Length</td><td width="90" valign="top">integer</td><td width="176" valign="top">30</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/Annots</b></td><td width="90" valign="top">array</td><td width="190" valign="top">[7 0 R]</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">[0]</td><td width="90" valign="top">reference</td><td width="176" valign="top">7 0 R</td></tr></table></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><table align="right"><tr><td width="132" valign="top">/Count</td><td width="90" valign="top">integer</td><td width="218" valign="top">1</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="146" valign="top"><b>/AcroForm</b></td><td width="90" valign="top">dictionary</td><td width="232" valign="top">&lt;&lt; /Fields [7 0 R] /DA &lt;2f4631203130205&#8203;46620302067&gt; /DR &lt;&lt; /Font &lt;&lt; /F1 5 0 R &gt;&gt; &gt;&gt; &gt;&gt;</td></tr></table></summary><table align="right"><tr><td colspan="3"><details><summary><table align="right"><tr><td width="132" valign="top"><b>/Fields</b></td><td width="90" valign="top">array</td><td width="218" valign="top">[7 0 R]</td></tr></table></summary><table align="right"><tr><td colspan="3"><details><summary><table align="right"><tr><td width="118" valign="top"><b>[0]</b></td><td width="90" valign="top">reference</td><td width="204" valign="top">7 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="104" valign="top">/Type</td><td width="90" valign="top">name</td><td width="190" valign="top">/Annot</td></tr><tr><td width="104" valign="top">/Subtype</td><td width="90" valign="top">name</td><td width="190" valign="top">/Widget</td></tr><tr><td width="104" valign="top">/FT</td><td width="90" valign="top">name</td><td width="190" valign="top">/Tx</td></tr><tr><td width="104" valign="top">/T</td><td width="90" valign="top">string</td><td width="190" valign="top">&lt;6e616d65&gt;</td></tr><tr><td width="104" valign="top">/V</td><td width="90" valign="top">string</td><td width="190" valign="top">&lt;416e6e&gt;</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/Rect</b></td><td width="90" valign="top">array</td><td width="190" valign="top">[20 20 100 40]</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">[0]</td><td width="90" valign="top">integer</td><td width="176" valign="top">20</td></tr><tr><td width="90" valign="top">[1]</td><td width="90" valign="top">integer</td><td width="176" valign="top">20</td></tr><tr><td width="90" valign="top">[2]</td><td width="90" valign="top">integer</td><td width="176" valign="top">100</td></tr><tr><td width="90" valign="top">[3]</td><td width="90" valign="top">integer</td><td width="176" valign="top">40</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><table align="right"><tr><td width="104" valign="top">/F</td><td width="90" valign="top">integer</td><td width="190" valign="top">4</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/P</b></td><td width="90" valign="top">reference</td><td width="190" valign="top">3 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/Type</td><td width="90" valign="top">name</td><td width="176" valign="top">/Page</td></tr><tr><td width="90" valign="top">/Parent</td><td width="90" valign="top">reference</td><td width="176" valign="top">2 0 R</td></tr><tr><td width="90" valign="top">/MediaBox</td><td width="90" valign="top">array</td><td width="176" valign="top">[0 0 200 200]</td></tr><tr><td width="90" valign="top">/Resources</td><td width="90" valign="top">dictionary</td><td width="176" valign="top">&lt;&lt; /XObject &lt;&lt; /Fm1 6 0 R &gt;&gt; &gt;&gt;</td></tr><tr><td width="90" valign="top">/Contents</td><td width="90" valign="top">reference</td><td width="176" valign="top">4 0 R</td></tr><tr><td width="90" valign="top">/Annots</td><td width="90" valign="top">array</td><td width="176" valign="top">[7 0 R]</td></tr></table></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><table align="right"><tr><td width="104" valign="top">/DA</td><td width="90" valign="top">string</td><td width="190" valign="top">&lt;2f4631203130205&#8203;46620302067&gt;</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/AP</b></td><td width="90" valign="top">dictionary</td><td width="190" valign="top">&lt;&lt; /N 8 0 R &gt;&gt;</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/N</td><td width="90" valign="top">reference</td><td width="176" valign="top">8 0 R</td></tr></table></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table></details></td></tr>
<tr><td colspan="3"><table align="right"><tr><td width="132" valign="top">/DA</td><td width="90" valign="top">string</td><td width="218" valign="top">&lt;2f4631203130205&#8203;46620302067&gt;</td></tr></table></td></tr>
<tr><td colspan="3"><details><summary><table align="right"><tr><td width="132" valign="top"><b>/DR</b></td><td width="90" valign="top">dictionary</td><td width="218" valign="top">&lt;&lt; /Font &lt;&lt; /F1 5 0 R &gt;&gt; &gt;&gt;</td></tr></table></summary><table align="right"><tr><td colspan="3"><details><summary><table align="right"><tr><td width="118" valign="top"><b>/Font</b></td><td width="90" valign="top">dictionary</td><td width="204" valign="top">&lt;&lt; /F1 5 0 R &gt;&gt;</td></tr></table></summary><table align="right"><tr><td colspan="3"><details><summary><table align="right"><tr><td width="104" valign="top"><b>/F1</b></td><td width="90" valign="top">reference</td><td width="190" valign="top">5 0 R</td></tr></table></summary><table align="right"><tr><td colspan="3"><table align="right"><tr><td width="90" valign="top">/Type</td><td width="90" valign="top">name</td><td width="176" valign="top">/Font</td></tr><tr><td width="90" valign="top">/Subtype</td><td width="90" valign="top">name</td><td width="176" valign="top">/Type1</td></tr><tr><td width="90" valign="top">/BaseFont</td><td width="90" valign="top">name</td><td width="176" valign="top">/Helvetica</td></tr><tr><td width="90" valign="top">/Encoding</td><td width="90" valign="top">name</td><td width="176" valign="top">/WinAnsiEncoding</td></tr></table></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table>

*Not all nodes are shown.*


## Resources
The resources of a page name its fonts, XObjects, ExtGStates, colour spaces, patterns, shadings and marked-content properties. A font is a simple font, a Type0 font, or the CID font that a Type0 font uses; an XObject is an image or a form. A name that leads nowhere answers a null object, such as [`GtPdfiMissingFont`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiMissingFont.class.st), and a finding where an operation uses it.

## Annotations and appearances
An annotation is drawn through its appearance, a form stream chosen from its appearance dictionary and, for widgets with several states, its current state. Hidden annotations are recognised from their flags and draw nothing. An annotation without any appearance may still be drawn: MuPDF then synthesizes one, and no operator of the file corresponds to its marks. The widget of f5 is drawn by its appearance, a framed box with the word Ann.


| Property | Value |
| --- | --- |
| Subtype | Form |
| Object | 8 0 obj (stream) |
| BBox | \[0 0 80 20\] |
| Matrix | \[1 0 0 1 0 0\] |
| Resources | resources from 8 0 obj (stream) |


Showcase: [Showcase 12: Full font vs subset](Showcase-12-Full-font-vs-subset). Next: [Content streams and operators](Content-streams-and-operators).

