Every object of the model opens in the inspector, and every item of a list opens the object it shows. The views are the best description of the objects: to understand a page, an operation or a change, open it and go through its tabs.

## Source views
Objects that come from the bytes of the file, such as segments, objects, values, operations and findings, have a Source view: the bytes they come from, with their range highlighted and scrolled into view. An object inside an object stream and an operation inside a compressed content stream point into the decoded bytes of that stream.

## Forwarded views
When a tab of one object shows a view of another object, it is a forwarded view. The Anatomy tab of a document, for instance, is the Segments view of its scan. It looks the same, and it keeps the knowledge that it belongs to the other object.

## Null objects
Absent things are objects too: a document scanned without a backend has no dump, a page without a raster has no raster, an operation that draws nothing has no area. Their views say what is missing instead of failing.

## From a document to a glyph
Open the Pages view of a document and choose a page. Its Operations view lists every operation; the `Tj` that shows a word opens with its Text and Characters views, a character opens to its glyph, and the glyph's Geometry gives its matrix and advance. The Rendered view of the `Tj` highlights its glyphs on the page. The way back starts at the page's Rendered view: a click answers a point query, whose owners open the operations that drew there.


| Page | Raster | Object | Media box | Annotations | Page dump |
| --- | --- | --- | --- | --- | --- |
| 1 | ![](images/Exploring-with-the-views-1.png) | 3 | \[0 0 200 200\] | 0 | page dump 1 (object 3, 1 sources) |


