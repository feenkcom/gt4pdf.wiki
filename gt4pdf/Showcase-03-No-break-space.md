## What changed
A German house notice about new bicycle racks is laid out word by word, like the notice of showcase 02. In the correct B, the reference "§ 12" keeps its no-break space between the section sign and the number and is one word, with one `Tm` and one `TJ`. In A an ordinary space took its place: the reference splits into two words with an extra `Tm` and `TJ`, and two empty text operations remain behind "§". That line is justified again, so the words following the split shift.

## Why it happens
Copying a text through a form field or an editor that cleans up whitespace silently turns no-break spaces into ordinary ones.

## Look at

Operation changes: the changed `TJ`, with the deleted operations right beside it.


| Change | Category | A | B |
| --- | --- | --- | --- |
| changed | text moved | 33: 1 0 0 1 99.927 486 Tm | 33: 1 0 0 1 99.939 486 Tm |
| changed | text moved | 35: 1 0 0 1 124.748 486 Tm | 35: 1 0 0 1 124.773 486 Tm |
| changed | text changed | 36: \[\<047d\>\] TJ | 36: \[\<047d076004230424\>\] TJ |
| deleted | text deleted | 37: \[\] TJ | none |
| deleted | text deleted | 38: \<\> ' | none |
| changed | text moved | 39: 1 0 0 1 132.202 486 Tm | 37: 1 0 0 1 144.798 486 Tm |
| deleted | text deleted | 40: \[\<04230424\>\] TJ | none |
| deleted | text position deleted | 41: 1 0 0 1 144.875 486 Tm | none |
| changed | text moved | 43: 1 0 0 1 161.789 486 Tm | 39: 1 0 0 1 161.726 486 Tm |
| changed | text moved | 45: 1 0 0 1 223.927 486 Tm | 41: 1 0 0 1 223.876 486 Tm |
| changed | text moved | 47: 1 0 0 1 255.364 486 Tm | 43: 1 0 0 1 255.325 486 Tm |
| changed | text moved | 49: 1 0 0 1 301.048 486 Tm | 45: 1 0 0 1 301.023 486 Tm |
| changed | text moved | 51: 1 0 0 1 319.622 486 Tm | 47: 1 0 0 1 319.609 486 Tm |


Text difference of the changed `TJ`: "§" becomes "§ 12".


```
A  §
B  § 12

inserted  A     B 2   none -> <0760>   U+00A0
inserted  A     B 3   none -> <0423> 1 U+0031
inserted  A     B 4   none -> <0424> 2 U+0032
```


Changed glyphs of that `TJ`: the added characters outlined in B.

![GtPdfiShowcaseExamples>>#noBreakSpaceChangedWord](images/Showcase-03-No-break-space-1.png)

Move map of one of the words that moved.

![GtPdfiShowcaseExamples>>#noBreakSpaceMovedWord](images/Showcase-03-No-break-space-2.png)

Without mutool, the operation changes are the same, but texts show their codes and the pictures have no raster.

Explained in [Operation types and change categories](Operation-types-and-change-categories).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '03-no-break-space-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '03-no-break-space-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

