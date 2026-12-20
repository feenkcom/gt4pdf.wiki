## What changed
A shows the text in a simple TrueType font that embeds the whole font file, with one-byte codes and a widths array. B shows the same text in a Type0 font with a subset tag: its file holds only the glyphs used, its codes are two-byte glyph ids, and it has its own widths and a ToUnicode map. The pages look identical, yet every string has other bytes.

## Why it happens
The same text was written with another way of embedding its font.

## Look at

Changed glyphs of a changed `Tj`: the same glyphs, reached through different codes.

![GtPdfiShowcaseExamples>>#fontSubsetChangedText](images/Showcase-12-Full-font-vs-subset-1.png)

Widths of A's font, from its widths array.


| Code | Width (1/1000 em) |
| --- | --- |
| 32 | 200 |
| 33 | 289 |
| 34 | 425 |
| 35 | 497 |
| 36 | 497 |
| 37 | 824 |
| 38 | 609 |
| 39 | 249 |
| 40 | 303 |
| 41 | 303 |
| 42 | 418 |
| 43 | 497 |
| 44 | 249 |
| 45 | 311 |
| 46 | 249 |
| 47 | 350 |
| 48 | 497 |
| 49 | 497 |
| 50 | 497 |
| 51 | 497 |
| 52 | 497 |
| 53 | 497 |
| 54 | 497 |
| 55 | 497 |
| 56 | 497 |
| 57 | 497 |
| 58 | 249 |
| 59 | 249 |
| 60 | 497 |
| 61 | 497 |
| 62 | 497 |
| 63 | 425 |
| 64 | 847 |
| 65 | 544 |
| 66 | 588 |
| 67 | 571 |
| 68 | 615 |
| 69 | 527 |
| 70 | 494 |
| 71 | 617 |
| 72 | 652 |
| 73 | 263 |
| 74 | 480 |
| 75 | 579 |
| 76 | 486 |
| 77 | 727 |
| 78 | 647 |
| 79 | 664 |
| 80 | 566 |
| 81 | 664 |
| 82 | 569 |
| 83 | 534 |
| 84 | 536 |
| 85 | 645 |
| 86 | 515 |
| 87 | 786 |
| 88 | 513 |
| 89 | 476 |
| 90 | 539 |
| 91 | 303 |
| 92 | 350 |
| 93 | 303 |
| 94 | 497 |
| 95 | 500 |
| 96 | 542 |
| 97 | 504 |
| 98 | 553 |
| 99 | 456 |
| 100 | 555 |
| 101 | 496 |
| 102 | 292 |
| 103 | 504 |
| 104 | 544 |
| 105 | 246 |
| 106 | 247 |
| 107 | 495 |
| 108 | 255 |
| 109 | 829 |
| 110 | 547 |
| 111 | 542 |
| 112 | 555 |
| 113 | 555 |
| 114 | 347 |
| 115 | 419 |
| 116 | 338 |
| 117 | 544 |
| 118 | 467 |
| 119 | 718 |
| 120 | 446 |
| 121 | 467 |
| 122 | 425 |
| 123 | 303 |
| 124 | 241 |
| 125 | 303 |
| 126 | 497 |
| 127 | 0 |
| 128 | 497 |
| 129 | 0 |
| 130 | 249 |
| 131 | 0 |
| 132 | 425 |
| 133 | 948 |
| 134 | 0 |
| 135 | 0 |
| 136 | 0 |
| 137 | 0 |
| 138 | 0 |
| 139 | 0 |
| 140 | 847 |
| 141 | 0 |
| 142 | 0 |
| 143 | 0 |
| 144 | 0 |
| 145 | 249 |
| 146 | 249 |
| 147 | 425 |
| 148 | 425 |
| 149 | 304 |
| 150 | 480 |
| 151 | 800 |
| 152 | 0 |
| 153 | 0 |
| 154 | 0 |
| 155 | 0 |
| 156 | 839 |
| 157 | 0 |
| 158 | 0 |
| 159 | 0 |
| 160 | 202 |
| 161 | 289 |
| 162 | 497 |
| 163 | 497 |
| 164 | 497 |
| 165 | 497 |
| 166 | 241 |
| 167 | 497 |
| 168 | 542 |
| 169 | 744 |
| 170 | 345 |
| 171 | 429 |
| 172 | 497 |
| 173 | 311 |
| 174 | 423 |
| 175 | 542 |
| 176 | 331 |
| 177 | 497 |
| 178 | 367 |
| 179 | 367 |
| 180 | 542 |
| 181 | 562 |
| 182 | 560 |
| 183 | 249 |
| 184 | 542 |
| 185 | 367 |
| 186 | 365 |
| 187 | 429 |
| 188 | 781 |
| 189 | 808 |
| 190 | 796 |
| 191 | 425 |
| 192 | 544 |
| 193 | 544 |
| 194 | 544 |
| 195 | 544 |
| 196 | 544 |
| 197 | 544 |
| 198 | 822 |
| 199 | 571 |
| 200 | 527 |
| 201 | 527 |
| 202 | 527 |
| 203 | 527 |
| 204 | 263 |
| 205 | 263 |
| 206 | 263 |
| 207 | 263 |
| 208 | 638 |
| 209 | 647 |
| 210 | 664 |
| 211 | 664 |
| 212 | 664 |
| 213 | 664 |
| 214 | 664 |
| 215 | 497 |
| 216 | 664 |
| 217 | 645 |
| 218 | 645 |
| 219 | 645 |
| 220 | 645 |
| 221 | 476 |
| 222 | 583 |
| 223 | 576 |
| 224 | 504 |
| 225 | 504 |
| 226 | 504 |
| 227 | 504 |
| 228 | 504 |
| 229 | 504 |
| 230 | 785 |
| 231 | 456 |
| 232 | 496 |
| 233 | 496 |
| 234 | 496 |
| 235 | 496 |
| 236 | 246 |
| 237 | 246 |
| 238 | 246 |
| 239 | 246 |
| 240 | 545 |
| 241 | 547 |
| 242 | 542 |
| 243 | 542 |
| 244 | 542 |
| 245 | 542 |
| 246 | 542 |
| 247 | 497 |
| 248 | 542 |
| 249 | 544 |
| 250 | 544 |
| 251 | 544 |
| 252 | 544 |
| 253 | 467 |
| 254 | 555 |
| 255 | 467 |


Widths of B's font, taken from its CID descendant.


| Code | Width (1/1000 em) |
| --- | --- |
| default (/DW) | 1000 |
| CID 1 | 200 |
| CID 2 | 544 |
| CID 3 | 588 |
| CID 5 | 615 |
| CID 19 | 569 |
| CID 20 | 534 |
| CID 21 | 536 |
| CID 28 | 504 |
| CID 29 | 553 |
| CID 30 | 456 |
| CID 31 | 555 |
| CID 32 | 496 |
| CID 33 | 292 |
| CID 34 | 504 |
| CID 35 | 544 |
| CID 36 | 246 |
| CID 38 | 495 |
| CID 39 | 255 |
| CID 40 | 829 |
| CID 41 | 547 |
| CID 42 | 542 |
| CID 43 | 555 |
| CID 45 | 347 |
| CID 46 | 419 |
| CID 47 | 338 |
| CID 48 | 544 |
| CID 49 | 467 |
| CID 50 | 718 |
| CID 52 | 467 |
| CID 53 | 425 |
| CID 285 | 496 |
| CID 1058 | 497 |
| CID 1059 | 497 |
| CID 1064 | 497 |
| CID 1067 | 497 |
| CID 1102 | 249 |
| CID 1103 | 249 |


Glyphs used by B's font: two-byte codes with their characters.


| Code | Unicode | Count |
| --- | --- | --- |
| \<0001\> | U+0020 | 64 |
| \<0002\> | A  U+0041 | 3 |
| \<0003\> | B  U+0042 | 1 |
| \<0005\> | D  U+0044 | 1 |
| \<0013\> | R  U+0052 | 1 |
| \<0014\> | S  U+0053 | 1 |
| \<0015\> | T  U+0054 | 2 |
| \<001c\> | a  U+0061 | 25 |
| \<001d\> | b  U+0062 | 8 |
| \<001e\> | c  U+0063 | 7 |
| \<001f\> | d  U+0064 | 14 |
| \<0020\> | e  U+0065 | 37 |
| \<0021\> | f  U+0066 | 9 |
| \<0022\> | g  U+0067 | 7 |
| \<0023\> | h  U+0068 | 9 |
| \<0024\> | i  U+0069 | 18 |
| \<0026\> | k  U+006B | 2 |
| \<0027\> | l  U+006C | 19 |
| \<0028\> | m  U+006D | 7 |
| \<0029\> | n  U+006E | 19 |
| \<002a\> | o  U+006F | 26 |
| \<002b\> | p  U+0070 | 5 |
| \<002d\> | r  U+0072 | 23 |
| \<002e\> | s  U+0073 | 16 |
| \<002f\> | t  U+0074 | 14 |
| \<0030\> | u  U+0075 | 6 |
| \<0031\> | v  U+0076 | 3 |
| \<0032\> | w  U+0077 | 5 |
| \<0034\> | y  U+0079 | 3 |
| \<0035\> | z  U+007A | 1 |
| \<011d\> | é  U+00E9 | 1 |
| \<0422\> | 0  U+0030 | 1 |
| \<0423\> | 1  U+0031 | 3 |
| \<0428\> | 6  U+0036 | 2 |
| \<042b\> | 9  U+0039 | 1 |
| \<044e\> | .  U+002E | 4 |
| \<044f\> | ,  U+002C | 3 |


Without mutool, the object and content differences remain, but glyphs come from the renderer, so the changed glyphs and the glyphs used cannot be shown.

Explained in [Document structure](Document-structure).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '12-font-subset-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '12-font-subset-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

