| | Drawing level | Flow level |
|---|---|---|
| Author writes | `GtPdfwScript` or a `GtPdfwPageSource`, with `GtPdfwPageBuilder` (§W6.5) | `GtPdfwFlowDocument` with `GtPdfwFlowBuilder` (§W8.2) or a chapter source |
| Before writing, explore | the commands | the chapters and their blocks, then the laid-out pages and their commands |
| Positions | given by the author, PDF coordinates (y up) | computed by the layout (top-down, converted) |
| Memory | a script: all its commands; a page source: one page | one chapter at a time |

Both produce commands; everything from §W6.3 on is shared. `aFlowDocument asScript` collects all its commands into a script (small
documents only).

