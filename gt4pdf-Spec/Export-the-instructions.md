Builds `spec/COMMON.md`, `spec/INSTRUCTIONS.md` and `spec/WRITER.md` from the pages of [Common instructions](Common-instructions), [Instructions](Instructions) and [Writer instructions](Writer-instructions), each in the order of the links on its index page. For each file it writes a notice, the first snippet of the index page (title and introduction), then, for each linked page, a `---` separator, `## <page title>` and the page's snippets. Text snippets are written as they are, and Pharo snippets as `pharo` code blocks.

The code is in [`GtPdfsInstructionsExport`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfs-Examples/GtPdfsInstructionsExport.class.st). Run the snippets in order: the first builds the three texts, the second compares them with the files, and the third writes the files that differ and answers their names. The example 
![GtPdfsInstructionsExportExamples>>#specFilesAreUpToDate](images/Export-the-instructions-1.png)
 fails when a file differs from a fresh export, and names the file and its first differing line.

```smalltalk
export := GtPdfsInstructionsExport gt4pdf.
export texts
```

```smalltalk
export differences
```

```smalltalk
export writeOutdatedFiles
```

