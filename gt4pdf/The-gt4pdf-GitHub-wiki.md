The [GitHub wiki of gt4pdf](https://github.com/feenkcom/gt4pdf/wiki) shows the pages of this database and of the database gt4pdf Spec. It is generated from them by [`LeGitHubWikiExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/Lepiter-GitHubWiki/LeGitHubWikiExport.class.st), of the package Lepiter-GitHubWiki. A change made in the wiki itself is lost when the wiki is generated again: change the Lepiter pages, then generate the wiki again.

## How the pages are written
The start page of this database becomes the Home page of the wiki. Every other page goes to a folder named after its database, under a name made of the letters and digits of its title; the sidebar shows the table of contents of each database. A text snippet keeps its Markdown: a page link becomes a link to the wiki page, an annotation of a class or method of gt4pdf becomes a link to its file in the main branch of gt4pdf, and an example becomes its picture in the `images` folder. Pharo snippets become code blocks. What cannot be written as it is in Lepiter is listed in the Problems view of the export.

## Previews as data
By default an export shows the preview of every example as a picture. [`LeGitHubWikiExport>>#exportViewsAsDeclared`](https://github.com/feenkcom/gt4pdf/blob/main/src/Lepiter-GitHubWiki/LeGitHubWikiExport.class.st), which [`LeGitHubWikiExport class>>#gt4pdf`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/LeGitHubWikiExport.extension.st#L4) uses, writes the preview as Markdown when its view is a list, columned list, tree, columned tree or text whose items are text: a list becomes a Markdown list, a columned list a Markdown table, a tree nested `<details>` elements, open where the view expands its nodes, and a text a code block. Other views, such as pictures of PDF pages, stay pictures. The package GToolkit-Phlow-Export does this without knowing the wiki, so other exporters can use it ([`GtPhlowExportedViewBuilder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedViewBuilder.class.st)); it keeps exports small ([`GtPhlowExportedViewBuilder>>#maximumRows`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedViewBuilder.class.st), [`GtPhlowExportedViewBuilder>>#maximumNodes`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedViewBuilder.class.st), [`GtPhlowExportedViewBuilder>>#maximumDepth`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedViewBuilder.class.st), [`GtPhlowExportedViewBuilder>>#maximumTextSize`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedViewBuilder.class.st)) and says on the page when it leaves rows out. A preview that fails, because its example or its view fails, is shown as a picture and listed in the Problems view ([`GtPhlowExportedFailure`](https://github.com/feenkcom/gt4pdf/blob/main/src/GToolkit-Phlow-Export/GtPhlowExportedFailure.class.st)).

A view declares how it wants to be exported at the end of its view method: `exportAsPicture`, `exportAsData`, or `exportAsDataWithPictures`, which keeps a table whose cells are elements, such as swatches or thumbnails, as a table with a picture in those cells ([`GtPdfiColorOperation>>#gtColorFor:`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiColorOperation.class.st#L37)). The Previews view of each wiki page tells how each of its previews was exported; [`LeGitHubWikiPreviewExamples`](https://github.com/feenkcom/gt4pdf/blob/main/src/Lepiter-GitHubWiki-Examples/LeGitHubWikiPreviewExamples.class.st) shows the Markdown of each kind.

Below, the Summary of the export of a small database of two pages; its Pages, Problems, Sidebar and Files views show what the wiki receives.


| Item | Value |
| --- | --- |
| Databases | Wiki examples |
| Directory | /wiki |
| Pages | 2 |
| Images | 0 rendered of 0 |
| Previews | 0 as data of 0 |
| Problems | 0 |
| Code repositories | example/project |


## Generate the wiki again
1. Commit and push the changes of gt4pdf first: the code links point to the main branch, at the lines of the local files.
2. Clone `https://github.com/feenkcom/gt4pdf.wiki.git` with Iceberg, so that it is known as the repository gt4pdf.wiki.
3. Run the snippet below. It renders the pictures of the examples and replaces only what it generates: `Home.md`, `_Sidebar.md`, `_Footer.md`, the folders of the databases and the `images` folder. It answers the export: its Problems view must be empty.
4. In the folder of the wiki clone, commit every change, including removed files, and push: `git add --all`, `git commit -m "Generate the wiki again"`, `git push`.

The configuration is [`LeGitHubWikiExport class>>#gt4pdf`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/LeGitHubWikiExport.extension.st#L4). An agent follows the same steps, and checks that `(LeGitHubWikiExport gt4pdf export) problems` is empty before it commits.

```smalltalk
LeGitHubWikiExport gt4pdf export
```

