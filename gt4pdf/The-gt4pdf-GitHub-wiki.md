The [GitHub wiki of gt4pdf](https://github.com/feenkcom/gt4pdf/wiki) shows the pages of this database and of the database gt4pdf Spec. It is generated from them by [`LeGitHubWikiExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/Lepiter-GitHubWiki/LeGitHubWikiExport.class.st), of the package Lepiter-GitHubWiki. A change made in the wiki itself is lost when the wiki is generated again: change the Lepiter pages, then generate the wiki again.

## How the pages are written
The start page of this database becomes the Home page of the wiki. Every other page goes to a folder named after its database, under a name made of the letters and digits of its title; the sidebar shows the table of contents of each database. A text snippet keeps its Markdown: a page link becomes a link to the wiki page, an annotation of a class or method of gt4pdf becomes a link to its file in the main branch of gt4pdf, and an example becomes its picture in the `images` folder. Pharo snippets become code blocks. What cannot be written as it is in Lepiter is listed in the Problems view of the export.

Below, the Summary of the export of a small database of two pages; its Pages, Problems, Sidebar and Files views show what the wiki receives.

![LeGitHubWikiExportExamples>>#export](images/The-gt4pdf-GitHub-wiki-1.png)

## Generate the wiki again
1. Commit and push the changes of gt4pdf first: the code links point to the main branch, at the lines of the local files.
2. Clone `https://github.com/feenkcom/gt4pdf.wiki.git` with Iceberg, so that it is known as the repository gt4pdf.wiki.
3. Run the snippet below. It renders the pictures of the examples and replaces only what it generates: `Home.md`, `_Sidebar.md`, `_Footer.md`, the folders of the databases and the `images` folder. It answers the export: its Problems view must be empty.
4. In the folder of the wiki clone, commit every change, including removed files, and push: `git add --all`, `git commit -m "Generate the wiki again"`, `git push`.

The configuration is [`LeGitHubWikiExport class>>#gt4pdf`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/LeGitHubWikiExport.extension.st#L4). An agent follows the same steps, and checks that `(LeGitHubWikiExport gt4pdf export) problems` is empty before it commits.

```smalltalk
LeGitHubWikiExport gt4pdf export
```

