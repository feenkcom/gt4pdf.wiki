## The effective object table
With a backend, the document has one object for each object the backend reports: its value comes from the backend, its byte range, revision and location from the scan. An object known to only one of the two readings, or a stream in one and not in the other, gets a finding. A reference resolves in the table of the object that holds it, so every reference in a view opens the object it names.

## Pages
The pages are those of the backend, in its order; without a backend they come from a walk of the page tree. Resources, media box, crop box and rotation are inherited from the nearest ancestor in the tree that defines them, and a page knows which node supplied its resources. Fixture f5 has one page that draws a form XObject and carries a widget annotation; its object tree opens from the trailer.

![GtPdfiDocumentExamples>>#f5Document](images/Document-structure-1.png)

## Resources
The resources of a page name its fonts, XObjects, ExtGStates, colour spaces, patterns, shadings and marked-content properties. A font is a simple font, a Type0 font, or the CID font that a Type0 font uses; an XObject is an image or a form. A name that leads nowhere answers a null object, such as [`GtPdfiMissingFont`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiMissingFont.class.st), and a finding where an operation uses it.

## Annotations and appearances
An annotation is drawn through its appearance, a form stream chosen from its appearance dictionary and, for widgets with several states, its current state. Hidden annotations are recognised from their flags and draw nothing. An annotation without any appearance may still be drawn: MuPDF then synthesizes one, and no operator of the file corresponds to its marks. The widget of f5 is drawn by its appearance, a framed box with the word Ann.

![GtPdfiDocumentExamples>>#f5Annotation](images/Document-structure-2.png)

Showcase: [Showcase 12: Full font vs subset](Showcase-12-Full-font-vs-subset). Next: [Content streams and operators](Content-streams-and-operators).

