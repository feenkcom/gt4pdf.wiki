## Filter chains
A stream may be encoded several times over. [`GtPdfiStreamDecoder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiStreamDecoder.class.st) reads the `/Filter` and `/DecodeParms` entries and builds a chain of [`GtPdfiStreamFilter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiStreamFilter.class.st) objects, one class per filter, each handing its output to the next. After Flate or LZW, a predictor restores the rows when the parameters name one. Below, page content compressed with Flate and written as ASCII85 decodes back to its operators.


```
q 80 0 0 40 20 140 cm /Im1 Do Q q 80 0 0 40 100 140 cm /Im2 Do Q 0 0 1 rg 20 20 160 100 re f
```


LZW codes widen as the table of the decoder fills; `/EarlyChange` decides whether they widen one entry early. [`lzwEarlyChange`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiFilterExamples.class.st#L700) encodes the same data with both settings; decoding with the wrong one fails.

## Damaged data
When a filter meets bytes it cannot decode, the scan goes on: the stream keeps its raw data, and a finding names the object, the filter and the problem. A single final ASCII85 digit gives no byte: it is ignored, as in MuPDF, and still reported. A filter or predictor gt4pdf does not implement, such as `/Crypt`, is an unsupported feature instead.


| Severity | Kind | Description | Subject |
| --- | --- | --- | --- |
| warning | StreamDecodeFailed | object 4: ASCII85Decode failed: the byte 7B at offset 15 is not a base-85 digit | 4 0 obj (stream) |
| info | UnsupportedFeature | filter /Crypt | 5 0 obj (stream) |
| warning | StreamDecodeFailed | object 6: the PNG row at offset 0 has the unknown filter type 7 and is decoded as None | 6 0 obj (stream) |


## Encoded images
When the last filter of an image is a codec (`/DCTDecode`, `/CCITTFaxDecode`, `/JPXDecode` or `/JBIG2Decode`), the filters before it are undone, and the rest becomes [`GtPdfiEncodedImageData`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiEncodedImageData.class.st): the bytes the codec reads, with the codec and its parameters. A JPEG is shown directly; images in the other codecs are drawn only by the backend.

![GtPdfiFilterExamples>>#encodedJpegImage](images/Filters-encoded-images-and-block-balance-1.png)

## Block balance
A content stream opens and closes four kinds of blocks: `q` and `Q`, `BT` and `ET`, `BMC` or `BDC` with `EMC`, and `BX` and `EX`. Each kind is matched on its own, so marked content that ends inside an open `q` raises no finding. A closer with no opener of its kind, or an opener still open at the end, is reported as [`GtPdfiUnbalancedBlockFinding`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiUnbalancedBlockFinding.class.st), and so is a `BT` inside an open text object. The first example interleaves two kinds; the second closes each once too often.


<table>
<tr><th width="260">Node</th><th width="195">Kind</th></tr>
<tr><td colspan="2"><details><summary><table align="right"><tr><td width="224" valign="top"><b>marked content BDC...EMC (operations 0-3, not closed)</b></td><td width="181" valign="top">block</td></tr></table></summary><table align="right"><tr><td colspan="2"><details><summary><table align="right"><tr><td width="210" valign="top"><b>save block q...Q (operations 1-3)</b></td><td width="167" valign="top">block</td></tr></table></summary><table align="right"><tr><td colspan="2"><table align="right"><tr><td width="196" valign="top">2: EMC</td><td width="153" valign="top">operation (marked content)</td></tr></table></td></tr>
</table></details></td></tr>
</table></details></td></tr>
</table>



| Severity | Kind | Description | Subject |
| --- | --- | --- | --- |
| warning | UnbalancedBlock | 2 unbalanced block operations: Q (operation 4) has no open q to close; EMC (operation 5) has no open BMC or BDC to close | 4: Q |


Next: [The backend: dumps and mutool](The-backend-dumps-and-mutool).

