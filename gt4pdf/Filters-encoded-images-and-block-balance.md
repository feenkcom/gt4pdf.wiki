## Filter chains
A stream may be encoded several times over. [`GtPdfiStreamDecoder`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiStreamDecoder.class.st) reads the `/Filter` and `/DecodeParms` entries and builds a chain of [`GtPdfiStreamFilter`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiStreamFilter.class.st) objects, one class per filter, each handing its output to the next. After Flate or LZW, a predictor restores the rows when the parameters name one. Below, page content compressed with Flate and written as ASCII85 decodes back to its operators.

![GtPdfiFilterExamples>>#ascii85AndFlateChain](images/Filters-encoded-images-and-block-balance-1.png)

LZW codes widen as the table of the decoder fills; `/EarlyChange` decides whether they widen one entry early. [`Instance of CompiledMethod did not understand #lzwEarlyChange`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Examples/GtPdfiFilterExamples.class.st#L700) encodes the same data with both settings; decoding with the wrong one fails.

## Damaged data
When a filter meets bytes it cannot decode, the scan goes on: the stream keeps its raw data, and a finding names the object, the filter and the problem. A single final ASCII85 digit gives no byte: it is ignored, as in MuPDF, and still reported. A filter or predictor gt4pdf does not implement, such as `/Crypt`, is an unsupported feature instead.

![GtPdfiFilterExamples>>#malformedStreamsScan](images/Filters-encoded-images-and-block-balance-2.png)

## Encoded images
When the last filter of an image is a codec (`/DCTDecode`, `/CCITTFaxDecode`, `/JPXDecode` or `/JBIG2Decode`), the filters before it are undone, and the rest becomes [`GtPdfiEncodedImageData`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiEncodedImageData.class.st): the bytes the codec reads, with the codec and its parameters. A JPEG is shown directly; images in the other codecs are drawn only by the backend.

![GtPdfiFilterExamples>>#encodedJpegImage](images/Filters-encoded-images-and-block-balance-3.png)

## Block balance
A content stream opens and closes four kinds of blocks: `q` and `Q`, `BT` and `ET`, `BMC` or `BDC` with `EMC`, and `BX` and `EX`. Each kind is matched on its own, so marked content that ends inside an open `q` raises no finding. A closer with no opener of its kind, or an opener still open at the end, is reported as [`GtPdfiUnbalancedBlockFinding`](https://github.com/feenkcom/gt4pdf/blob/main/src/GtPdfi-Model/GtPdfiUnbalancedBlockFinding.class.st), and so is a `BT` inside an open text object. The first example interleaves two kinds; the second closes each once too often.

![GtPdfiContentExamples>>#interleavedMarkedContentAndSave](images/Filters-encoded-images-and-block-balance-4.png)

![GtPdfiContentExamples>>#unbalancedClosersWithinTheirKinds](images/Filters-encoded-images-and-block-balance-5.png)

Next: [The backend: dumps and mutool](The-backend-dumps-and-mutool).

