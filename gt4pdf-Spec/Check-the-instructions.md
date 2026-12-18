Read-only checks of the pages of [Common instructions](Common-instructions), [Instructions](Instructions) and [Writer instructions](Writer-instructions). Run them after editing; both answer an empty collection when everything is fine. Whether the files are up to date is the second snippet of [Export the instructions](Export-the-instructions).

Text snippets that Lepiter cannot parse. They still export as they are written, but they render badly in GT. The usual cause is a `((` or `))`, which Lepiter reads as a block reference: reword it.

```smalltalk
| database |
database := LeDatabasesRegistry defaultLogicalDatabase databaseNamed: 'gt4pdf Spec'.
#('Common instructions' 'Instructions' 'Writer instructions') flatCollect: [:indexTitle |
	((database pageNamed: indexTitle) allOutgoingTextualLinks collect: [:link | database pageNamed: link targetPageTitle])
		flatCollect: [:page |
			((page allChildrenDepthFirst select: [:snippet | snippet isTextSnippet]) select: [:snippet | | broken |
				broken := false.
				snippet ast withAllNodesDo: [:node | node isErrorNode ifTrue: [broken := true]].
				broken]) collect: [:snippet | page title -> snippet contentAsString lines first]]]
```

Links of this database that point to no page. A `[[…]]` written outside backticks becomes a page link; inside backticks it stays text.

```smalltalk
| database |
database := LeDatabasesRegistry defaultLogicalDatabase databaseNamed: 'gt4pdf Spec'.
database pages flatCollect: [:page |
	(page allOutgoingTextualLinks reject: [:link | link isExistingPage])
		collect: [:link | page title -> link targetPageTitle]]
```

