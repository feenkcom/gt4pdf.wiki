## The effective object table
With a backend, the document has one object for each object the backend reports: its value comes from the backend, its byte range, revision and location from the scan. An object known to only one of the two readings, or a stream in one and not in the other, gets a finding. A reference resolves in the table of the object that holds it, so every reference in a view opens the object it names.

## Pages
The pages are those of the backend, in its order; without a backend they come from a walk of the page tree. Resources, media box, crop box and rotation are inherited from the nearest ancestor in the tree that defines them, and a page knows which node supplied its resources. Fixture f5 has one page that draws a form XObject and carries a widget annotation; its object tree opens from the trailer.


*Key · Kind · Value*

<ul>
<li>/Size · integer · 9</li>
<li><details><summary>/Root · reference · 1 0 R</summary>
<ul>
<li>/Type · name · /Catalog</li>
<li><details><summary>/Pages · reference · 2 0 R</summary>
<ul>
<li>/Type · name · /Pages</li>
<li><details><summary>/Kids · array · [3 0 R]</summary>
<ul>
<li><details><summary>[0] · reference · 3 0 R</summary>
<ul>
<li>/Type · name · /Page</li>
<li><details><summary>/Parent · reference · 2 0 R</summary>
<ul>
<li>/Type · name · /Pages</li>
<li>/Kids · array · [3 0 R]</li>
<li>/Count · integer · 1</li>
</ul>
</details></li>
<li><details><summary>/MediaBox · array · [0 0 200 200]</summary>
<ul>
<li>[0] · integer · 0</li>
<li>[1] · integer · 0</li>
<li>[2] · integer · 200</li>
<li>[3] · integer · 200</li>
</ul>
</details></li>
<li><details><summary>/Resources · dictionary · &lt;&lt; /XObject &lt;&lt; /Fm1 6 0 R &gt;&gt; &gt;&gt;</summary>
<ul>
<li>/XObject · dictionary · &lt;&lt; /Fm1 6 0 R &gt;&gt;</li>
</ul>
</details></li>
<li><details><summary>/Contents · reference · 4 0 R</summary>
<ul>
<li>/Length · integer · 30</li>
</ul>
</details></li>
<li><details><summary>/Annots · array · [7 0 R]</summary>
<ul>
<li>[0] · reference · 7 0 R</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li>/Count · integer · 1</li>
</ul>
</details></li>
<li><details><summary>/AcroForm · dictionary · &lt;&lt; /Fields [7 0 R] /DA &lt;2f463120313020546620302067&gt; /DR &lt;&lt; /Font &lt;&lt; /F1 5 0 R &gt;&gt; &gt;&gt; &gt;&gt;</summary>
<ul>
<li><details><summary>/Fields · array · [7 0 R]</summary>
<ul>
<li><details><summary>[0] · reference · 7 0 R</summary>
<ul>
<li>/Type · name · /Annot</li>
<li>/Subtype · name · /Widget</li>
<li>/FT · name · /Tx</li>
<li>/T · string · &lt;6e616d65&gt;</li>
<li>/V · string · &lt;416e6e&gt;</li>
<li><details><summary>/Rect · array · [20 20 100 40]</summary>
<ul>
<li>[0] · integer · 20</li>
<li>[1] · integer · 20</li>
<li>[2] · integer · 100</li>
<li>[3] · integer · 40</li>
</ul>
</details></li>
<li>/F · integer · 4</li>
<li><details><summary>/P · reference · 3 0 R</summary>
<ul>
<li>/Type · name · /Page</li>
<li>/Parent · reference · 2 0 R</li>
<li>/MediaBox · array · [0 0 200 200]</li>
<li>/Resources · dictionary · &lt;&lt; /XObject &lt;&lt; /Fm1 6 0 R &gt;&gt; &gt;&gt;</li>
<li>/Contents · reference · 4 0 R</li>
<li>/Annots · array · [7 0 R]</li>
</ul>
</details></li>
<li>/DA · string · &lt;2f463120313020546620302067&gt;</li>
<li><details><summary>/AP · dictionary · &lt;&lt; /N 8 0 R &gt;&gt;</summary>
<ul>
<li>/N · reference · 8 0 R</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
<li>/DA · string · &lt;2f463120313020546620302067&gt;</li>
<li><details><summary>/DR · dictionary · &lt;&lt; /Font &lt;&lt; /F1 5 0 R &gt;&gt; &gt;&gt;</summary>
<ul>
<li><details><summary>/Font · dictionary · &lt;&lt; /F1 5 0 R &gt;&gt;</summary>
<ul>
<li><details><summary>/F1 · reference · 5 0 R</summary>
<ul>
<li>/Type · name · /Font</li>
<li>/Subtype · name · /Type1</li>
<li>/BaseFont · name · /Helvetica</li>
<li>/Encoding · name · /WinAnsiEncoding</li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>
</details></li>
</ul>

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

