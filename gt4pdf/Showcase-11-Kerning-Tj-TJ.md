## What changed
A library upgrade turns pair kerning on. A shows each line with one `Tj`; B shows it with a `TJ` whose array tightens pairs such as To, Wa or AV. The producer string changes too.

## Why it happens
A newer version of the library that writes the file kerns letter pairs.

## Look at

Side by side (operations): each `Tj` deleted and each `TJ` inserted, since different operators are never paired.

![GtPdfiShowcaseExamples>>#kerningTjPageDiff](images/Showcase-11-Kerning-Tj-TJ-1.png)

Cells side by side: the kerned letters, shifted by fractions of a point.


| i | j | A | B | Difference | Differing pixels | Largest difference |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-2.png) | ![](images/Showcase-11-Kerning-Tj-TJ-3.png) | ![](images/Showcase-11-Kerning-Tj-TJ-4.png) | 8 | 140 |
| 4 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-5.png) | ![](images/Showcase-11-Kerning-Tj-TJ-6.png) | ![](images/Showcase-11-Kerning-Tj-TJ-7.png) | 23 | 138 |
| 5 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-8.png) | ![](images/Showcase-11-Kerning-Tj-TJ-9.png) | ![](images/Showcase-11-Kerning-Tj-TJ-10.png) | 34 | 239 |
| 6 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-11.png) | ![](images/Showcase-11-Kerning-Tj-TJ-12.png) | ![](images/Showcase-11-Kerning-Tj-TJ-13.png) | 44 | 254 |
| 7 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-14.png) | ![](images/Showcase-11-Kerning-Tj-TJ-15.png) | ![](images/Showcase-11-Kerning-Tj-TJ-16.png) | 43 | 253 |
| 8 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-17.png) | ![](images/Showcase-11-Kerning-Tj-TJ-18.png) | ![](images/Showcase-11-Kerning-Tj-TJ-19.png) | 32 | 237 |
| 9 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-20.png) | ![](images/Showcase-11-Kerning-Tj-TJ-21.png) | ![](images/Showcase-11-Kerning-Tj-TJ-22.png) | 19 | 180 |
| 10 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-23.png) | ![](images/Showcase-11-Kerning-Tj-TJ-24.png) | ![](images/Showcase-11-Kerning-Tj-TJ-25.png) | 23 | 215 |
| 11 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-26.png) | ![](images/Showcase-11-Kerning-Tj-TJ-27.png) | ![](images/Showcase-11-Kerning-Tj-TJ-28.png) | 29 | 217 |
| 12 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-29.png) | ![](images/Showcase-11-Kerning-Tj-TJ-30.png) | ![](images/Showcase-11-Kerning-Tj-TJ-31.png) | 28 | 229 |
| 13 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-32.png) | ![](images/Showcase-11-Kerning-Tj-TJ-33.png) | ![](images/Showcase-11-Kerning-Tj-TJ-34.png) | 16 | 217 |
| 14 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-35.png) | ![](images/Showcase-11-Kerning-Tj-TJ-36.png) | ![](images/Showcase-11-Kerning-Tj-TJ-37.png) | 42 | 214 |
| 15 | 4 | ![](images/Showcase-11-Kerning-Tj-TJ-38.png) | ![](images/Showcase-11-Kerning-Tj-TJ-39.png) | ![](images/Showcase-11-Kerning-Tj-TJ-40.png) | 8 | 237 |
| 3 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-41.png) | ![](images/Showcase-11-Kerning-Tj-TJ-42.png) | ![](images/Showcase-11-Kerning-Tj-TJ-43.png) | 51 | 231 |
| 4 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-44.png) | ![](images/Showcase-11-Kerning-Tj-TJ-45.png) | ![](images/Showcase-11-Kerning-Tj-TJ-46.png) | 109 | 219 |
| 5 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-47.png) | ![](images/Showcase-11-Kerning-Tj-TJ-48.png) | ![](images/Showcase-11-Kerning-Tj-TJ-49.png) | 66 | 232 |
| 6 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-50.png) | ![](images/Showcase-11-Kerning-Tj-TJ-51.png) | ![](images/Showcase-11-Kerning-Tj-TJ-52.png) | 86 | 245 |
| 7 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-53.png) | ![](images/Showcase-11-Kerning-Tj-TJ-54.png) | ![](images/Showcase-11-Kerning-Tj-TJ-55.png) | 104 | 255 |
| 8 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-56.png) | ![](images/Showcase-11-Kerning-Tj-TJ-57.png) | ![](images/Showcase-11-Kerning-Tj-TJ-58.png) | 118 | 250 |
| 9 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-59.png) | ![](images/Showcase-11-Kerning-Tj-TJ-60.png) | ![](images/Showcase-11-Kerning-Tj-TJ-61.png) | 139 | 255 |
| 10 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-62.png) | ![](images/Showcase-11-Kerning-Tj-TJ-63.png) | ![](images/Showcase-11-Kerning-Tj-TJ-64.png) | 84 | 242 |
| 11 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-65.png) | ![](images/Showcase-11-Kerning-Tj-TJ-66.png) | ![](images/Showcase-11-Kerning-Tj-TJ-67.png) | 122 | 254 |
| 12 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-68.png) | ![](images/Showcase-11-Kerning-Tj-TJ-69.png) | ![](images/Showcase-11-Kerning-Tj-TJ-70.png) | 110 | 255 |
| 13 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-71.png) | ![](images/Showcase-11-Kerning-Tj-TJ-72.png) | ![](images/Showcase-11-Kerning-Tj-TJ-73.png) | 93 | 246 |
| 14 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-74.png) | ![](images/Showcase-11-Kerning-Tj-TJ-75.png) | ![](images/Showcase-11-Kerning-Tj-TJ-76.png) | 118 | 249 |
| 15 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-77.png) | ![](images/Showcase-11-Kerning-Tj-TJ-78.png) | ![](images/Showcase-11-Kerning-Tj-TJ-79.png) | 33 | 237 |
| 16 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-80.png) | ![](images/Showcase-11-Kerning-Tj-TJ-81.png) | ![](images/Showcase-11-Kerning-Tj-TJ-82.png) | 35 | 221 |
| 17 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-83.png) | ![](images/Showcase-11-Kerning-Tj-TJ-84.png) | ![](images/Showcase-11-Kerning-Tj-TJ-85.png) | 16 | 222 |
| 18 | 5 | ![](images/Showcase-11-Kerning-Tj-TJ-86.png) | ![](images/Showcase-11-Kerning-Tj-TJ-87.png) | ![](images/Showcase-11-Kerning-Tj-TJ-88.png) | 5 | 212 |
| 3 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-89.png) | ![](images/Showcase-11-Kerning-Tj-TJ-90.png) | ![](images/Showcase-11-Kerning-Tj-TJ-91.png) | 45 | 231 |
| 4 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-92.png) | ![](images/Showcase-11-Kerning-Tj-TJ-93.png) | ![](images/Showcase-11-Kerning-Tj-TJ-94.png) | 92 | 199 |
| 5 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-95.png) | ![](images/Showcase-11-Kerning-Tj-TJ-96.png) | ![](images/Showcase-11-Kerning-Tj-TJ-97.png) | 97 | 243 |
| 6 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-98.png) | ![](images/Showcase-11-Kerning-Tj-TJ-99.png) | ![](images/Showcase-11-Kerning-Tj-TJ-100.png) | 58 | 221 |
| 7 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-101.png) | ![](images/Showcase-11-Kerning-Tj-TJ-102.png) | ![](images/Showcase-11-Kerning-Tj-TJ-103.png) | 143 | 247 |
| 8 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-104.png) | ![](images/Showcase-11-Kerning-Tj-TJ-105.png) | ![](images/Showcase-11-Kerning-Tj-TJ-106.png) | 109 | 253 |
| 9 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-107.png) | ![](images/Showcase-11-Kerning-Tj-TJ-108.png) | ![](images/Showcase-11-Kerning-Tj-TJ-109.png) | 104 | 214 |
| 10 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-110.png) | ![](images/Showcase-11-Kerning-Tj-TJ-111.png) | ![](images/Showcase-11-Kerning-Tj-TJ-112.png) | 107 | 247 |
| 11 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-113.png) | ![](images/Showcase-11-Kerning-Tj-TJ-114.png) | ![](images/Showcase-11-Kerning-Tj-TJ-115.png) | 92 | 255 |
| 12 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-116.png) | ![](images/Showcase-11-Kerning-Tj-TJ-117.png) | ![](images/Showcase-11-Kerning-Tj-TJ-118.png) | 101 | 250 |
| 13 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-119.png) | ![](images/Showcase-11-Kerning-Tj-TJ-120.png) | ![](images/Showcase-11-Kerning-Tj-TJ-121.png) | 123 | 255 |
| 14 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-122.png) | ![](images/Showcase-11-Kerning-Tj-TJ-123.png) | ![](images/Showcase-11-Kerning-Tj-TJ-124.png) | 113 | 242 |
| 15 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-125.png) | ![](images/Showcase-11-Kerning-Tj-TJ-126.png) | ![](images/Showcase-11-Kerning-Tj-TJ-127.png) | 101 | 247 |
| 16 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-128.png) | ![](images/Showcase-11-Kerning-Tj-TJ-129.png) | ![](images/Showcase-11-Kerning-Tj-TJ-130.png) | 118 | 242 |
| 17 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-131.png) | ![](images/Showcase-11-Kerning-Tj-TJ-132.png) | ![](images/Showcase-11-Kerning-Tj-TJ-133.png) | 141 | 239 |
| 18 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-134.png) | ![](images/Showcase-11-Kerning-Tj-TJ-135.png) | ![](images/Showcase-11-Kerning-Tj-TJ-136.png) | 48 | 233 |
| 19 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-137.png) | ![](images/Showcase-11-Kerning-Tj-TJ-138.png) | ![](images/Showcase-11-Kerning-Tj-TJ-139.png) | 16 | 208 |
| 20 | 6 | ![](images/Showcase-11-Kerning-Tj-TJ-140.png) | ![](images/Showcase-11-Kerning-Tj-TJ-141.png) | ![](images/Showcase-11-Kerning-Tj-TJ-142.png) | 4 | 218 |
| 3 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-143.png) | ![](images/Showcase-11-Kerning-Tj-TJ-144.png) | ![](images/Showcase-11-Kerning-Tj-TJ-145.png) | 18 | 126 |
| 4 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-146.png) | ![](images/Showcase-11-Kerning-Tj-TJ-147.png) | ![](images/Showcase-11-Kerning-Tj-TJ-148.png) | 71 | 129 |
| 5 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-149.png) | ![](images/Showcase-11-Kerning-Tj-TJ-150.png) | ![](images/Showcase-11-Kerning-Tj-TJ-151.png) | 80 | 108 |
| 6 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-152.png) | ![](images/Showcase-11-Kerning-Tj-TJ-153.png) | ![](images/Showcase-11-Kerning-Tj-TJ-154.png) | 88 | 129 |
| 7 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-155.png) | ![](images/Showcase-11-Kerning-Tj-TJ-156.png) | ![](images/Showcase-11-Kerning-Tj-TJ-157.png) | 74 | 246 |
| 8 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-158.png) | ![](images/Showcase-11-Kerning-Tj-TJ-159.png) | ![](images/Showcase-11-Kerning-Tj-TJ-160.png) | 87 | 246 |
| 9 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-161.png) | ![](images/Showcase-11-Kerning-Tj-TJ-162.png) | ![](images/Showcase-11-Kerning-Tj-TJ-163.png) | 108 | 255 |
| 10 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-164.png) | ![](images/Showcase-11-Kerning-Tj-TJ-165.png) | ![](images/Showcase-11-Kerning-Tj-TJ-166.png) | 97 | 243 |
| 11 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-167.png) | ![](images/Showcase-11-Kerning-Tj-TJ-168.png) | ![](images/Showcase-11-Kerning-Tj-TJ-169.png) | 112 | 245 |
| 12 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-170.png) | ![](images/Showcase-11-Kerning-Tj-TJ-171.png) | ![](images/Showcase-11-Kerning-Tj-TJ-172.png) | 94 | 255 |
| 13 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-173.png) | ![](images/Showcase-11-Kerning-Tj-TJ-174.png) | ![](images/Showcase-11-Kerning-Tj-TJ-175.png) | 95 | 255 |
| 14 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-176.png) | ![](images/Showcase-11-Kerning-Tj-TJ-177.png) | ![](images/Showcase-11-Kerning-Tj-TJ-178.png) | 53 | 243 |
| 15 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-179.png) | ![](images/Showcase-11-Kerning-Tj-TJ-180.png) | ![](images/Showcase-11-Kerning-Tj-TJ-181.png) | 86 | 238 |
| 16 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-182.png) | ![](images/Showcase-11-Kerning-Tj-TJ-183.png) | ![](images/Showcase-11-Kerning-Tj-TJ-184.png) | 65 | 216 |
| 17 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-185.png) | ![](images/Showcase-11-Kerning-Tj-TJ-186.png) | ![](images/Showcase-11-Kerning-Tj-TJ-187.png) | 84 | 225 |
| 18 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-188.png) | ![](images/Showcase-11-Kerning-Tj-TJ-189.png) | ![](images/Showcase-11-Kerning-Tj-TJ-190.png) | 84 | 245 |
| 19 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-191.png) | ![](images/Showcase-11-Kerning-Tj-TJ-192.png) | ![](images/Showcase-11-Kerning-Tj-TJ-193.png) | 88 | 240 |
| 20 | 7 | ![](images/Showcase-11-Kerning-Tj-TJ-194.png) | ![](images/Showcase-11-Kerning-Tj-TJ-195.png) | ![](images/Showcase-11-Kerning-Tj-TJ-196.png) | 24 | 248 |
| 5 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-197.png) | ![](images/Showcase-11-Kerning-Tj-TJ-198.png) | ![](images/Showcase-11-Kerning-Tj-TJ-199.png) | 3 | 129 |
| 6 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-200.png) | ![](images/Showcase-11-Kerning-Tj-TJ-201.png) | ![](images/Showcase-11-Kerning-Tj-TJ-202.png) | 69 | 129 |
| 7 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-203.png) | ![](images/Showcase-11-Kerning-Tj-TJ-204.png) | ![](images/Showcase-11-Kerning-Tj-TJ-205.png) | 57 | 245 |
| 8 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-206.png) | ![](images/Showcase-11-Kerning-Tj-TJ-207.png) | ![](images/Showcase-11-Kerning-Tj-TJ-208.png) | 95 | 248 |
| 9 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-209.png) | ![](images/Showcase-11-Kerning-Tj-TJ-210.png) | ![](images/Showcase-11-Kerning-Tj-TJ-211.png) | 60 | 255 |
| 10 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-212.png) | ![](images/Showcase-11-Kerning-Tj-TJ-213.png) | ![](images/Showcase-11-Kerning-Tj-TJ-214.png) | 68 | 248 |
| 11 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-215.png) | ![](images/Showcase-11-Kerning-Tj-TJ-216.png) | ![](images/Showcase-11-Kerning-Tj-TJ-217.png) | 77 | 248 |
| 12 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-218.png) | ![](images/Showcase-11-Kerning-Tj-TJ-219.png) | ![](images/Showcase-11-Kerning-Tj-TJ-220.png) | 75 | 252 |
| 13 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-221.png) | ![](images/Showcase-11-Kerning-Tj-TJ-222.png) | ![](images/Showcase-11-Kerning-Tj-TJ-223.png) | 83 | 248 |
| 14 | 8 | ![](images/Showcase-11-Kerning-Tj-TJ-224.png) | ![](images/Showcase-11-Kerning-Tj-TJ-225.png) | ![](images/Showcase-11-Kerning-Tj-TJ-226.png) | 6 | 217 |


Without mutool, the deleted and inserted operations are the same, but there is no pixel diff for the second view.

Explained in [Content streams and operators](Content-streams-and-operators).

## Build it yourself

```smalltalk
| folder backend documentA documentB |
folder := GtPdfiFixtures specDirectory parent / 'showcases'.
backend := GtPdfiMutoolBackend rasterScale: 1.
documentA := GtPdfiDocument file: folder / '11-kerning-tj-a.pdf' backend: backend.
documentB := GtPdfiDocument file: folder / '11-kerning-tj-b.pdf' backend: backend.
GtPdfiDocumentDiff from: documentA to: documentB
```

