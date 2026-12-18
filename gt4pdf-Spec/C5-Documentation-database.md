Each part documents itself, in its documentation phase, in the Lepiter database `gt4pdf` (folder `lepiter-gt4pdf/` at the root of the
repository). Part A's documentation phase creates it (§C5.2); a later part adds pages to it. A part's document gives its page tree, page
sizes and live content, and may change a rule of this section explicitly.

### C5.1 Rules
1. **Audience and tone.** The pages are for people, not for an agent. They are neutral and factual, in the present tense, and give no
   instructions to the reader beyond how to open things. No phases, milestones, decision numbers or rule-by-rule detail, and no fact
   file is named. The start page says once that the full specification is in `spec/` in the repository.
2. **Only what the code and the instructions support.** Every statement is true of the code in the image and consistent with the
   instructions and their facts files. No plans, no comparisons with other tools, no performance claims.
3. **Nothing project-internal or tied to one organisation.** No names of companies, customers or people, and no e-mail addresses. No
   machine paths such as drive letters or user folders: paths are relative to the repository, or `FileLocator` expressions. No image,
   package or class that plain GT and the packages of the parts do not have. If additional instructions (§C0.4) add a package, the pages
   do not mention it.
4. **Write, do not copy.** No sequence of 12 or more consecutive words from `spec/` or `showcases/README.md`. No copied code, JSON or
   tables: refer to examples, classes and methods instead (§C5.3). A number appears only where a live snippet next to it shows it, as an
   inline example value, or where it describes the invented content of a fixture or showcase.
5. **Short.** The sizes a part gives are upper bounds. One idea per text snippet.
6. **Tools.**
   - Create pages and text snippets with the image's Lepiter MCP tools: `createLepiterPage`, `createLepiterSnippets` (with
     `parentSnippetUid` for nesting), `editLepiterSnippets` and `getLepiterPageContents`. Remove what turns out wrong with
     `removeLepiterSnippets` and `removeLepiterPage`.
   - `createLepiterPage` and `getLepiterPageContents` take a `databaseId`: the database's `uuidString`. The snippet tools find the page by
     its uid in the registered databases, so they work only after the registration of §C5.2.
   - In a documentation phase, `smalltalkCodeEvaluation` may: create and register the database (§C5.2) and set its name and table of
     contents; create pages; add example snippets with their properties, which the MCP tool cannot set (§C5.3); run the checks of §C5.4.
   - Never write, rename or delete files of the database with file tools. Never change another database, and never set a user e-mail.

### C5.2 The database
- Folder `lepiter-gt4pdf/` at the root of the gt4pdf repository (next to `spec/`), database name `gt4pdf`, its own uuid: never copy files
  from another Lepiter folder (other Lepiter folders of the repository are unrelated).
- Part A's documentation phase creates it through the Lepiter store, which writes `lepiter.properties` (schema and a new uuid) and
  `attachments/` itself, names it at once (without a name Lepiter derives one from the path), and registers it with the logical database.
  The repository is found through Iceberg, as GT projects do:

```pharo
| folder created logical database |
folder := (IceRepository registry detect: [:each | each name = 'gt4pdf']) repositoryDirectory / 'lepiter-gt4pdf'.
created := LeLocalStoreLoad current loadAndMonitorFrom: folder.
created databaseName: 'gt4pdf'.
created monitor stopMonitoring.
logical := LeDatabasesRegistry defaultLogicalDatabase.
logical properties addRegisteredDirectory: folder.
logical reload.
database := logical databaseNamed: 'gt4pdf'.
database monitor saveDelay: Duration zero.
database uuidString
```

- When the folder already exists and its `lepiter.properties` names the database `gt4pdf`, run the same expression without the three
  lines that use `created` (Lepiter ignores a directory that is already registered); when it names another database, stop and ask (§C0.3).
- `repositoryDirectory` answers a `FileLocator`. Keep the expression exactly as it is, and always register the folder with it: another form
  of the same folder, such as its `asFileReference`, is another URL and registers the database twice.
- The comment of `addRegisteredDirectory:` calls it deprecated. It is what GT projects use; do not look for a replacement.
- `saveDelay: Duration zero` makes the session write every change at once instead of after 30 seconds. Run that line again after every
  `reload`.
- Pages: `createLepiterPage`, or `database pageBuilder title: aString; add`. Titles are unique in a database. The start page is the table
  of contents (`database tableOfContentsPageID: startPage uid`).
- Lepiter writes `<page uid>.bak` whenever it rewrites a page file; the repository's `.gitignore` excludes them; leave them.
- In some images `LeDatabasesRegistry defaultLogicalDatabase properties localFile` is `nil`, and then the registration lives only in
  memory. That is enough: check 2 of §C5.4 shows that the files alone make the database.
- **Registration after loading.** A fresh image that loads the project through Metacello does not know the databases until they are
  registered: `BaselineOfGt4PDF loadLepiter` registers `lepiter-spec` and `lepiter-gt4pdf` (the README says so). It finds the repository
  through Iceberg, so the repository must be known to Iceberg (a `github://` load, or the clone added to Iceberg, §C6). Do not change the
  baseline, the README or anything else outside the database folder and the part's packages for it.

### C5.3 Snippets
- **Live objects are example snippets** on existing examples that answer an object of the part. Each is nested under the text snippet
  that introduces it and has `noCode: true`, `previewShowSelector:` naming one `<gtView>` method of the object the example answers, and
  `previewHeight:` between 250 and 450. At most two snippets per page are `previewExpanded: true`, and expanded snippets use only
  examples that do not run mutool. `createLepiterSnippets` creates an example snippet without these properties, so add example snippets
  with an evaluation:

```pharo
aParentSnippet := (aPage allChildrenSnippetsMatching: [:each | each uid uidString = aSnippetUidString]) anyOne.
aParentSnippet addSnippet: (LeExampleSnippet new
    exampleBehaviorName: 'AnExamplesClass';
    exampleSelector: #anExample;
    noCode: true;
    previewShowSelector: #gtSomeViewFor:;
    previewHeight: 300;
    previewExpanded: true;
    yourself)
```

  `aSnippetUidString` is the `snippetUid` that `createLepiterSnippets` answered.
- **Mutool examples** (examples that run mutool) may answer an object of another class, or one in another state, when mutool is missing. Their preview selector must be a view
  of both answers; otherwise the snippet stays collapsed and the text says what is seen without mutool. To see the answers without mutool,
  build the same objects in a read-only evaluation with `GtPdfiMutoolBackend executable: aFileReference rasterScale: 1` on a file that does
  not exist.
- **Slow examples** (seconds or more: corpus checks, views examples, exports with figures) are never previewed. Name them with a
  `{{gtClass:…}}` or `{{gtMethod:…}}` annotation instead.
- **In text**, use annotations instead of copies: `{{gtClass:AClass}}`; `{{gtMethod:AClass>>#aSelector|label=#selector}}` for a view or
  method; `{{gtExample:AClass>>#anExample|label=#aUnarySelector}}` for a value of an example's result — this runs the example when the page
  renders, so use it only on fast examples that do not run mutool. `[[Page title]]` links only to pages of this database. Lepiter renders
  headings (`#`, `##`), `**bold**`, `` `code` `` and `- ` lists inside a snippet; it does not render tables: put tabular content as nested
  snippets, one per row.
- **Pharo snippets** only where no example answers the object to show. They have no side effects: they build and answer an object, write
  no files and register nothing; at most three lines.
- No pictures and no attachments: the views are the pictures.

### C5.4 Checks
Run them as read-only evaluations after the last change, and report each result.
1. **Saved**: `database monitor hasChanges` is false; the folder holds `lepiter.properties` and one `.lepiter` file per page.
2. **Loads from the files alone**: `LeLocalStoreLoad current onlyLoadReadOnlyFrom: folder` answers a database with the same page count, the
   name `gt4pdf` and the table of contents set.
3. **Links**: every textual link has its page (for every page, each link of `allOutgoingTextualLinks` answers true to `isExistingPage`) — and
   every page is reached from the start page by
   following links breadth-first (`allOutgoingTextualLinks`, `database pageNamed: link targetPageTitle`).
4. **Code references**: `(LeMissingCodeReferencesModelVisitor new missingReferencesInPage: page) isNotEmpty` is false for every page, with a
   new visitor per page.
5. **Example snippets**: each has `doesReferenceExist` and `noCode` true; its example runs without error and answers an instance of a class
   of the part; its preview selector is a `<gtView>` method of that class (for mutool examples, of both answers, unless the snippet stays
   collapsed).
6. **Pharo snippets**: each evaluates without error and answers an object.
7. **Rendering**: each page renders in a `BlScripter`, as GT's own Lepiter examples render pages (`LePictureByScripterExamples>>
   scripterWithPage:`): `extent: 1000 @ 4000` on the scripter before `element:`, then `pulse`. There is no error, and the number of
   `LeExampleSnippetElement`s equals the number of example snippets of the page (raise the height for taller pages). Do not build the
   element in a plain `BlSpace` from an evaluation: the text editor then fails with `BrEditorWrongThreadError`.
8. **Not copied**: no sequence of 12 consecutive words of any text snippet occurs in the Markdown files of `spec/` (recursively) or in
   `showcases/README.md`, compared in lower case, splitting on whitespace and punctuation.
9. **Neutral**: no text snippet contains an e-mail address, a drive letter or `pharo-local`, or names a company, customer or person; every
   class named in an annotation or an example snippet is in the packages of the parts or in plain GT; `lepiter.properties` has no
   `userEmail`, and every e-mail field of the page files is `<unknown>` (read the files; do not change them).
10. **Examples**: every example of the part (and of the parts it uses) still passes, leaving out `<noTest>` examples, each MCP call under
    40 s (§C4.2); the part's document may say more.

