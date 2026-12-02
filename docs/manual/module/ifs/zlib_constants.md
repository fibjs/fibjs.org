# Module zlib_constants
The zlib_constants [module](module.md) enumerates the [constants](constants.md) of the [zlib](zlib.md) library bundled

with fibjs: flush codes, status and error codes, compression levels, strategies, window
and memory bounds, codec type ids, and the library version

The [module](module.md) is not requireable on its own; load it through the `constants` property of the
[zlib](zlib.md) [module](module.md). The values describe the [zlib](zlib.md) C library version 1.3.1 linked into this build
and are accepted by the `flush`, `level`, `windowBits`, `memLevel` and `strategy`
parameters of the compression classes; the codec type ids (`DEFLATE`, `GZIP`, ...) are
also exported.

Concepts:

- **Flush modes**: Z_NO_FLUSH lets the compressor buffer and decide when to emit;
  Z_PARTIAL_FLUSH emits the pending output at a partial-block boundary; Z_SYNC_FLUSH emits
  all pending output aligned to a byte boundary and keeps the compression dictionary, so
  the peer can decode the piece immediately; Z_FULL_FLUSH additionally resets the
  dictionary, so decompression can restart from that point; Z_BLOCK stops at the next
  deflate block boundary; Z_FINISH ends the stream and writes the trailer.
- **Status and error codes**: Z_OK (0) and Z_STREAM_END (1) are success states; Z_NEED_DICT
  asks for a preset dictionary; the negative values (Z_ERRNO, Z_STREAM_ERROR, Z_DATA_ERROR,
  Z_MEM_ERROR, Z_BUF_ERROR, Z_VERSION_ERROR) are [zlib](zlib.md) return codes. A failed call throws an
  Error whose `code` is the status name, for example 'Z_DATA_ERROR'; the numeric constant
  is the [zlib](zlib.md) return value, not the error number.
- **Levels and strategies**: Z_NO_COMPRESSION (0) to Z_BEST_COMPRESSION (9) trade speed for
  size and Z_DEFAULT_COMPRESSION (-1) lets [zlib](zlib.md) choose (level 6 today). Z_DEFAULT_STRATEGY
  suits ordinary data, Z_FILTERED favors data produced by a filter, Z_HUFFMAN_ONLY and
  Z_RLE restrict LZ matching, and Z_FIXED disables dynamic Huffman codes.
- **Bounds**: Z_MIN_WINDOWBITS through Z_MAX_WINDOWBITS and Z_MIN_MEMLEVEL through
  Z_MAX_MEMLEVEL bound the codec options; Z_MIN_CHUNK, Z_MAX_CHUNK (-1 means unlimited) and Z_DEFAULT_CHUNK describe chunk sizes.
- **Where options apply**: the codec classes (`new [zlib.Deflate](zlib.md#Deflate)(...)`, `new [zlib.Gzip](zlib.md#Gzip)(...)`
  and the rest) read level, windowBits, memLevel and strategy; the one-shot functions only
  read level, so pass the other options to a codec instance.

Import:

```JavaScript
const constants = require('zlib').constants;
```

Example 1 — flush control on a streaming codec:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

// _processChunk(data, flushFlag) drives one codec step at a time.
const deflate = new zlib.Deflate();
const head = deflate._processChunk('hello ', C.Z_NO_FLUSH); // header only
const middle = deflate._processChunk('world', C.Z_SYNC_FLUSH); // decodable piece
const tail = deflate._processChunk('', C.Z_FINISH); // trailer

console.log(head.length, middle.length, tail.length); // 2 17 6
const packed = Buffer.concat([head, middle, tail]);
console.log(zlib.inflate(packed).toString()); // hello world
```

Example 2 — compression levels:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;
const text = 'abc'.repeat(1000);

// Z_NO_COMPRESSION stores, Z_BEST_COMPRESSION spends CPU to shrink.
const stored = zlib.deflate(text, {
    level: C.Z_NO_COMPRESSION
});
const packed = zlib.deflate(text, {
    level: C.Z_BEST_COMPRESSION
});
console.log(stored.length > packed.length); // true

// Without a level the one-shot uses Z_DEFAULT_COMPRESSION (-1).
console.log(C.Z_DEFAULT_COMPRESSION, C.Z_MIN_LEVEL, C.Z_MAX_LEVEL); // -1 -1 9
console.log(zlib.deflate(text).length ===
    zlib.deflate(text, {
        level: C.Z_DEFAULT_COMPRESSION
    }).length); // true
```

Example 3 — strategies and error codes:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;
const text = 'The quick brown fox jumps over the lazy dog. '.repeat(50);

// Strategies are codec-constructor options: HUFFMAN_ONLY gives up LZ matching.
const plain = new zlib.Deflate({
    strategy: C.Z_DEFAULT_STRATEGY
});
const huff = new zlib.Deflate({
    strategy: C.Z_HUFFMAN_ONLY
});
const a = plain._processChunk(text, C.Z_FINISH);
const b = huff._processChunk(text, C.Z_FINISH);
console.log(a.length < b.length); // true

// A failed inflate reports the zlib status name in err.code.
try {
    zlib.inflate(Buffer.from('not a zlib stream'));
} catch (e) {
    console.log(e.code); // Z_DATA_ERROR
}
console.log(C.Z_OK, C.Z_STREAM_END, C.Z_DATA_ERROR, C.Z_VERSION_ERROR); // 0 1 -3 -6
```

## Constants
        
### Z_NO_FLUSH
**Performs no flush operation**

```JavaScript
const zlib_constants.Z_NO_FLUSH = 0;
```

--------------------------
### Z_PARTIAL_FLUSH
**Performs a partial flush operation**

```JavaScript
const zlib_constants.Z_PARTIAL_FLUSH = 1;
```

--------------------------
### Z_SYNC_FLUSH
**Synchronous flush, waits for all pending output to be flushed**

```JavaScript
const zlib_constants.Z_SYNC_FLUSH = 2;
```

--------------------------
### Z_FULL_FLUSH
**Full flush, waits for all output to be flushed and resets the internal state**

```JavaScript
const zlib_constants.Z_FULL_FLUSH = 3;
```

--------------------------
### Z_FINISH
**Finishes the compression or decompression operation**

```JavaScript
const zlib_constants.Z_FINISH = 4;
```

--------------------------
### Z_BLOCK
**Stops compression at the end of the current block**

```JavaScript
const zlib_constants.Z_BLOCK = 5;
```

--------------------------
### Z_OK
**The operation completed successfully**

```JavaScript
const zlib_constants.Z_OK = 0;
```

--------------------------
### Z_STREAM_END
**End of the compression or decompression stream**

```JavaScript
const zlib_constants.Z_STREAM_END = 1;
```

--------------------------
### Z_NEED_DICT
**A dictionary is required to continue the operation**

```JavaScript
const zlib_constants.Z_NEED_DICT = 2;
```

--------------------------
### Z_ERRNO
**A system error occurred**

```JavaScript
const zlib_constants.Z_ERRNO = -1;
```

--------------------------
### Z_STREAM_ERROR
**Inconsistent stream state or invalid parameter**

```JavaScript
const zlib_constants.Z_STREAM_ERROR = -2;
```

--------------------------
### Z_DATA_ERROR
**The input data is corrupted**

```JavaScript
const zlib_constants.Z_DATA_ERROR = -3;
```

--------------------------
### Z_MEM_ERROR
**Memory allocation failed**

```JavaScript
const zlib_constants.Z_MEM_ERROR = -4;
```

--------------------------
### Z_BUF_ERROR
**[Buffer](../../object/ifs/Buffer.md) error**

```JavaScript
const zlib_constants.Z_BUF_ERROR = -5;
```

--------------------------
### Z_VERSION_ERROR
**Version mismatch**

```JavaScript
const zlib_constants.Z_VERSION_ERROR = -6;
```

--------------------------
### Z_NO_COMPRESSION
**No compression**

```JavaScript
const zlib_constants.Z_NO_COMPRESSION = 0;
```

--------------------------
### Z_BEST_SPEED
**Fastest compression speed**

```JavaScript
const zlib_constants.Z_BEST_SPEED = 1;
```

--------------------------
### Z_BEST_COMPRESSION
**Best compression ratio**

```JavaScript
const zlib_constants.Z_BEST_COMPRESSION = 9;
```

--------------------------
### Z_DEFAULT_COMPRESSION
**Default compression level**

```JavaScript
const zlib_constants.Z_DEFAULT_COMPRESSION = -1;
```

--------------------------
### Z_FILTERED
**Filtered compression strategy**

```JavaScript
const zlib_constants.Z_FILTERED = 1;
```

--------------------------
### Z_HUFFMAN_ONLY
**Huffman coding only**

```JavaScript
const zlib_constants.Z_HUFFMAN_ONLY = 2;
```

--------------------------
### Z_RLE
**Run-length [encoding](encoding.md)**

```JavaScript
const zlib_constants.Z_RLE = 3;
```

--------------------------
### Z_FIXED
**Fixed Huffman coding**

```JavaScript
const zlib_constants.Z_FIXED = 4;
```

--------------------------
### Z_DEFAULT_STRATEGY
**Default compression strategy**

```JavaScript
const zlib_constants.Z_DEFAULT_STRATEGY = 0;
```

--------------------------
### ZLIB_VERNUM
**[zlib](zlib.md) version number (4880 is [zlib](zlib.md) 1.3.1)**

```JavaScript
const zlib_constants.ZLIB_VERNUM = 4880;
```

--------------------------
### DEFLATE
**deflate compression**

```JavaScript
const zlib_constants.DEFLATE = 1;
```

--------------------------
### INFLATE
**inflate decompression**

```JavaScript
const zlib_constants.INFLATE = 2;
```

--------------------------
### GZIP
**gzip compression**

```JavaScript
const zlib_constants.GZIP = 3;
```

--------------------------
### GUNZIP
**gunzip decompression**

```JavaScript
const zlib_constants.GUNZIP = 4;
```

--------------------------
### DEFLATERAW
**deflateRaw compression**

```JavaScript
const zlib_constants.DEFLATERAW = 5;
```

--------------------------
### INFLATERAW
**inflateRaw decompression**

```JavaScript
const zlib_constants.INFLATERAW = 6;
```

--------------------------
### UNZIP
**unzip decompression**

```JavaScript
const zlib_constants.UNZIP = 7;
```

--------------------------
### BROTLI_DECODE
**Brotli decoding**

```JavaScript
const zlib_constants.BROTLI_DECODE = 8;
```

--------------------------
### BROTLI_ENCODE
**Brotli [encoding](encoding.md)**

```JavaScript
const zlib_constants.BROTLI_ENCODE = 9;
```

--------------------------
### Z_MIN_WINDOWBITS
**Minimum window size**

```JavaScript
const zlib_constants.Z_MIN_WINDOWBITS = 8;
```

--------------------------
### Z_MAX_WINDOWBITS
**Maximum window size**

```JavaScript
const zlib_constants.Z_MAX_WINDOWBITS = 15;
```

--------------------------
### Z_DEFAULT_WINDOWBITS
**Default window size**

```JavaScript
const zlib_constants.Z_DEFAULT_WINDOWBITS = 15;
```

--------------------------
### Z_MIN_CHUNK
**Minimum chunk size**

```JavaScript
const zlib_constants.Z_MIN_CHUNK = 64;
```

--------------------------
### Z_MAX_CHUNK
**Maximum chunk size; -1 means unlimited**

```JavaScript
const zlib_constants.Z_MAX_CHUNK = -1;
```

--------------------------
### Z_DEFAULT_CHUNK
**Default chunk size**

```JavaScript
const zlib_constants.Z_DEFAULT_CHUNK = 16384;
```

--------------------------
### Z_MIN_MEMLEVEL
**Minimum memory level**

```JavaScript
const zlib_constants.Z_MIN_MEMLEVEL = 1;
```

--------------------------
### Z_MAX_MEMLEVEL
**Maximum memory level**

```JavaScript
const zlib_constants.Z_MAX_MEMLEVEL = 9;
```

--------------------------
### Z_DEFAULT_MEMLEVEL
**Default memory level**

```JavaScript
const zlib_constants.Z_DEFAULT_MEMLEVEL = 8;
```

--------------------------
### Z_MIN_LEVEL
**Minimum compression level**

```JavaScript
const zlib_constants.Z_MIN_LEVEL = -1;
```

--------------------------
### Z_MAX_LEVEL
**Maximum compression level**

```JavaScript
const zlib_constants.Z_MAX_LEVEL = 9;
```

--------------------------
### Z_DEFAULT_LEVEL
**Default compression level**

```JavaScript
const zlib_constants.Z_DEFAULT_LEVEL = -1;
```

--------------------------
### ZSTD_COMPRESS
**zstd compression codec type id**

```JavaScript
const zlib_constants.ZSTD_COMPRESS = 10;
```

--------------------------
### ZSTD_DECOMPRESS
**zstd decompression codec type id**

```JavaScript
const zlib_constants.ZSTD_DECOMPRESS = 11;
```

--------------------------
### ZSTD_e_continue
**zstd end directive: keep buffering input**

```JavaScript
const zlib_constants.ZSTD_e_continue = 0;
```

--------------------------
### ZSTD_e_flush
**zstd end directive: emit everything produced so far**

```JavaScript
const zlib_constants.ZSTD_e_flush = 1;
```

--------------------------
### ZSTD_e_end
**zstd end directive: finish the frame and write its trailer**

```JavaScript
const zlib_constants.ZSTD_e_end = 2;
```

--------------------------
### ZSTD_fast
**zstd compression strategy: fastest, no matching**

```JavaScript
const zlib_constants.ZSTD_fast = 1;
```

--------------------------
### ZSTD_dfast
**zstd compression strategy: double fast**

```JavaScript
const zlib_constants.ZSTD_dfast = 2;
```

--------------------------
### ZSTD_greedy
**zstd compression strategy: greedy**

```JavaScript
const zlib_constants.ZSTD_greedy = 3;
```

--------------------------
### ZSTD_lazy
**zstd compression strategy: lazy**

```JavaScript
const zlib_constants.ZSTD_lazy = 4;
```

--------------------------
### ZSTD_lazy2
**zstd compression strategy: lazy2**

```JavaScript
const zlib_constants.ZSTD_lazy2 = 5;
```

--------------------------
### ZSTD_btlazy2
**zstd compression strategy: binary tree with lazy2**

```JavaScript
const zlib_constants.ZSTD_btlazy2 = 6;
```

--------------------------
### ZSTD_btopt
**zstd compression strategy: binary tree with optimal parsing**

```JavaScript
const zlib_constants.ZSTD_btopt = 7;
```

--------------------------
### ZSTD_btultra
**zstd compression strategy: binary tree, ultra**

```JavaScript
const zlib_constants.ZSTD_btultra = 8;
```

--------------------------
### ZSTD_btultra2
**zstd compression strategy: binary tree, ultra 2**

```JavaScript
const zlib_constants.ZSTD_btultra2 = 9;
```

--------------------------
### ZSTD_c_compressionLevel
**zstd parameter: compression level**

```JavaScript
const zlib_constants.ZSTD_c_compressionLevel = 100;
```

--------------------------
### ZSTD_c_windowLog
**zstd parameter: maximum back-reference distance, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_windowLog = 101;
```

--------------------------
### ZSTD_c_hashLog
**zstd parameter: size of the initial probe table, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_hashLog = 102;
```

--------------------------
### ZSTD_c_chainLog
**zstd parameter: size of the multi-probe search table, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_chainLog = 103;
```

--------------------------
### ZSTD_c_searchLog
**zstd parameter: number of search attempts, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_searchLog = 104;
```

--------------------------
### ZSTD_c_minMatch
**zstd parameter: minimum size of searched matches**

```JavaScript
const zlib_constants.ZSTD_c_minMatch = 105;
```

--------------------------
### ZSTD_c_targetLength
**zstd parameter: impact of this field depends on the strategy**

```JavaScript
const zlib_constants.ZSTD_c_targetLength = 106;
```

--------------------------
### ZSTD_c_strategy
**zstd parameter: compression strategy, see the ZSTD_* strategy [constants](constants.md)**

```JavaScript
const zlib_constants.ZSTD_c_strategy = 107;
```

--------------------------
### ZSTD_c_enableLongDistanceMatching
**zstd parameter: enable long distance matching**

```JavaScript
const zlib_constants.ZSTD_c_enableLongDistanceMatching = 160;
```

--------------------------
### ZSTD_c_ldmHashLog
**zstd parameter: long distance matcher table size, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_ldmHashLog = 161;
```

--------------------------
### ZSTD_c_ldmMinMatch
**zstd parameter: minimum match size of the long distance matcher**

```JavaScript
const zlib_constants.ZSTD_c_ldmMinMatch = 162;
```

--------------------------
### ZSTD_c_ldmBucketSizeLog
**zstd parameter: log size of each long distance matcher bucket**

```JavaScript
const zlib_constants.ZSTD_c_ldmBucketSizeLog = 163;
```

--------------------------
### ZSTD_c_ldmHashRateLog
**zstd parameter: long distance matcher hash rate, as a power of 2**

```JavaScript
const zlib_constants.ZSTD_c_ldmHashRateLog = 164;
```

--------------------------
### ZSTD_c_contentSizeFlag
**zstd parameter: write the content size into the frame header when known**

```JavaScript
const zlib_constants.ZSTD_c_contentSizeFlag = 200;
```

--------------------------
### ZSTD_c_checksumFlag
**zstd parameter: write a 32-bit content checksum at the end of the frame**

```JavaScript
const zlib_constants.ZSTD_c_checksumFlag = 201;
```

--------------------------
### ZSTD_c_dictIDFlag
**zstd parameter: write the dictionary id into the frame header**

```JavaScript
const zlib_constants.ZSTD_c_dictIDFlag = 202;
```

--------------------------
### ZSTD_c_nbWorkers
**zstd parameter: number of worker threads for multi-threaded compression**

```JavaScript
const zlib_constants.ZSTD_c_nbWorkers = 400;
```

--------------------------
### ZSTD_c_jobSize
**zstd parameter: size of one compression job, enforced when nbWorkers is set**

```JavaScript
const zlib_constants.ZSTD_c_jobSize = 401;
```

--------------------------
### ZSTD_c_overlapLog
**zstd parameter: overlap size between jobs, as a fraction of the window**

```JavaScript
const zlib_constants.ZSTD_c_overlapLog = 402;
```

--------------------------
### ZSTD_d_windowLogMax
**zstd parameter: largest window the decompressor reserves memory for**

```JavaScript
const zlib_constants.ZSTD_d_windowLogMax = 100;
```

--------------------------
### ZSTD_CLEVEL_DEFAULT
**zstd default compression level**

```JavaScript
const zlib_constants.ZSTD_CLEVEL_DEFAULT = 3;
```

--------------------------
### ZSTD_error_no_error
**zstd error: no error**

```JavaScript
const zlib_constants.ZSTD_error_no_error = 0;
```

--------------------------
### ZSTD_error_GENERIC
**zstd error: an unspecified error occurred**

```JavaScript
const zlib_constants.ZSTD_error_GENERIC = 1;
```

--------------------------
### ZSTD_error_prefix_unknown
**zstd error: the frame header is not recognized**

```JavaScript
const zlib_constants.ZSTD_error_prefix_unknown = 10;
```

--------------------------
### ZSTD_error_version_unsupported
**zstd error: the frame requires an unsupported library version**

```JavaScript
const zlib_constants.ZSTD_error_version_unsupported = 12;
```

--------------------------
### ZSTD_error_frameParameter_unsupported
**zstd error: a frame header parameter is not supported**

```JavaScript
const zlib_constants.ZSTD_error_frameParameter_unsupported = 14;
```

--------------------------
### ZSTD_error_frameParameter_windowTooLarge
**zstd error: the frame window is larger than the decoder allows**

```JavaScript
const zlib_constants.ZSTD_error_frameParameter_windowTooLarge = 16;
```

--------------------------
### ZSTD_error_corruption_detected
**zstd error: the input is corrupted**

```JavaScript
const zlib_constants.ZSTD_error_corruption_detected = 20;
```

--------------------------
### ZSTD_error_checksum_wrong
**zstd error: the content checksum does not match**

```JavaScript
const zlib_constants.ZSTD_error_checksum_wrong = 22;
```

--------------------------
### ZSTD_error_literals_headerWrong
**zstd error: the literals section header is malformed**

```JavaScript
const zlib_constants.ZSTD_error_literals_headerWrong = 24;
```

--------------------------
### ZSTD_error_dictionary_corrupted
**zstd error: the dictionary is corrupted**

```JavaScript
const zlib_constants.ZSTD_error_dictionary_corrupted = 30;
```

--------------------------
### ZSTD_error_dictionary_wrong
**zstd error: the dictionary does not match the frame**

```JavaScript
const zlib_constants.ZSTD_error_dictionary_wrong = 32;
```

--------------------------
### ZSTD_error_dictionaryCreation_failed
**zstd error: the dictionary could not be created**

```JavaScript
const zlib_constants.ZSTD_error_dictionaryCreation_failed = 34;
```

--------------------------
### ZSTD_error_parameter_unsupported
**zstd error: a parameter is not supported**

```JavaScript
const zlib_constants.ZSTD_error_parameter_unsupported = 40;
```

--------------------------
### ZSTD_error_parameter_combination_unsupported
**zstd error: this combination of parameters is not supported**

```JavaScript
const zlib_constants.ZSTD_error_parameter_combination_unsupported = 41;
```

--------------------------
### ZSTD_error_parameter_outOfBound
**zstd error: a parameter value is out of range**

```JavaScript
const zlib_constants.ZSTD_error_parameter_outOfBound = 42;
```

--------------------------
### ZSTD_error_tableLog_tooLarge
**zstd error: a table log is too large**

```JavaScript
const zlib_constants.ZSTD_error_tableLog_tooLarge = 44;
```

--------------------------
### ZSTD_error_maxSymbolValue_tooLarge
**zstd error: a maximum symbol value is too large**

```JavaScript
const zlib_constants.ZSTD_error_maxSymbolValue_tooLarge = 46;
```

--------------------------
### ZSTD_error_maxSymbolValue_tooSmall
**zstd error: a maximum symbol value is too small**

```JavaScript
const zlib_constants.ZSTD_error_maxSymbolValue_tooSmall = 48;
```

--------------------------
### ZSTD_error_stabilityCondition_notRespected
**zstd error: a stability condition is not respected**

```JavaScript
const zlib_constants.ZSTD_error_stabilityCondition_notRespected = 50;
```

--------------------------
### ZSTD_error_stage_wrong
**zstd error: the call is made at the wrong stage**

```JavaScript
const zlib_constants.ZSTD_error_stage_wrong = 60;
```

--------------------------
### ZSTD_error_init_missing
**zstd error: the context is not initialized**

```JavaScript
const zlib_constants.ZSTD_error_init_missing = 62;
```

--------------------------
### ZSTD_error_memory_allocation
**zstd error: memory allocation failed**

```JavaScript
const zlib_constants.ZSTD_error_memory_allocation = 64;
```

--------------------------
### ZSTD_error_workSpace_tooSmall
**zstd error: the workspace is too small**

```JavaScript
const zlib_constants.ZSTD_error_workSpace_tooSmall = 66;
```

--------------------------
### ZSTD_error_dstSize_tooSmall
**zstd error: the destination buffer is too small**

```JavaScript
const zlib_constants.ZSTD_error_dstSize_tooSmall = 70;
```

--------------------------
### ZSTD_error_srcSize_wrong
**zstd error: the source size does not match the pledged size**

```JavaScript
const zlib_constants.ZSTD_error_srcSize_wrong = 72;
```

--------------------------
### ZSTD_error_dstBuffer_null
**zstd error: the destination buffer is null**

```JavaScript
const zlib_constants.ZSTD_error_dstBuffer_null = 74;
```

--------------------------
### ZSTD_error_noForwardProgress_destFull
**zstd error: the destination filled up and no progress was made**

```JavaScript
const zlib_constants.ZSTD_error_noForwardProgress_destFull = 80;
```

--------------------------
### ZSTD_error_noForwardProgress_inputEmpty
**zstd error: the input is empty and no progress was made**

```JavaScript
const zlib_constants.ZSTD_error_noForwardProgress_inputEmpty = 82;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES = -30;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP = -25;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES = -21;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1 = -26;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2 = -27;
```

--------------------------
### BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS = -22;
```

--------------------------
### BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET = -19;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1 = -9;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2 = -10;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_CL_SPACE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_CL_SPACE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_CL_SPACE = -6;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT = -8;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_DICTIONARY
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_DICTIONARY (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_DICTIONARY = -12;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_DISTANCE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_DISTANCE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_DISTANCE = -16;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE = -3;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE = -1;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE = -7;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_PADDING_1
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_PADDING_1 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_PADDING_1 = -14;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_PADDING_2
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_PADDING_2 (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_PADDING_2 = -15;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_RESERVED
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_RESERVED (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_RESERVED = -2;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET = -4;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME = -5;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_TRANSFORM
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_TRANSFORM (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_TRANSFORM = -11;
```

--------------------------
### BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS = -13;
```

--------------------------
### BROTLI_DECODER_ERROR_INVALID_ARGUMENTS
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_INVALID_ARGUMENTS (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_INVALID_ARGUMENTS = -20;
```

--------------------------
### BROTLI_DECODER_ERROR_UNREACHABLE
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_ERROR_UNREACHABLE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_ERROR_UNREACHABLE = -31;
```

--------------------------
### BROTLI_DECODER_NEEDS_MORE_INPUT
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_NEEDS_MORE_INPUT (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_NEEDS_MORE_INPUT = 2;
```

--------------------------
### BROTLI_DECODER_NEEDS_MORE_OUTPUT
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_NEEDS_MORE_OUTPUT (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_NEEDS_MORE_OUTPUT = 3;
```

--------------------------
### BROTLI_DECODER_NO_ERROR
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_NO_ERROR (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_NO_ERROR = 0;
```

--------------------------
### BROTLI_DECODER_PARAM_DISABLE_RING_BUFFER_REALLOCATION
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_PARAM_DISABLE_RING_BUFFER_REALLOCATION (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_PARAM_DISABLE_RING_BUFFER_REALLOCATION = 0;
```

--------------------------
### BROTLI_DECODER_PARAM_LARGE_WINDOW
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_PARAM_LARGE_WINDOW (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_PARAM_LARGE_WINDOW = 1;
```

--------------------------
### BROTLI_DECODER_RESULT_ERROR
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_RESULT_ERROR (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_RESULT_ERROR = 0;
```

--------------------------
### BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT = 2;
```

--------------------------
### BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT = 3;
```

--------------------------
### BROTLI_DECODER_RESULT_SUCCESS
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_RESULT_SUCCESS (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_RESULT_SUCCESS = 1;
```

--------------------------
### BROTLI_DECODER_SUCCESS
**[zlib.constants](zlib.md#constants).BROTLI_DECODER_SUCCESS (brotli)**

```JavaScript
const zlib_constants.BROTLI_DECODER_SUCCESS = 1;
```

--------------------------
### BROTLI_DEFAULT_MODE
**[zlib.constants](zlib.md#constants).BROTLI_DEFAULT_MODE (brotli)**

```JavaScript
const zlib_constants.BROTLI_DEFAULT_MODE = 0;
```

--------------------------
### BROTLI_DEFAULT_QUALITY
**[zlib.constants](zlib.md#constants).BROTLI_DEFAULT_QUALITY (brotli)**

```JavaScript
const zlib_constants.BROTLI_DEFAULT_QUALITY = 11;
```

--------------------------
### BROTLI_DEFAULT_WINDOW
**[zlib.constants](zlib.md#constants).BROTLI_DEFAULT_WINDOW (brotli)**

```JavaScript
const zlib_constants.BROTLI_DEFAULT_WINDOW = 22;
```

--------------------------
### BROTLI_LARGE_MAX_WINDOW_BITS
**[zlib.constants](zlib.md#constants).BROTLI_LARGE_MAX_WINDOW_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_LARGE_MAX_WINDOW_BITS = 30;
```

--------------------------
### BROTLI_MAX_INPUT_BLOCK_BITS
**[zlib.constants](zlib.md#constants).BROTLI_MAX_INPUT_BLOCK_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_MAX_INPUT_BLOCK_BITS = 24;
```

--------------------------
### BROTLI_MAX_QUALITY
**[zlib.constants](zlib.md#constants).BROTLI_MAX_QUALITY (brotli)**

```JavaScript
const zlib_constants.BROTLI_MAX_QUALITY = 11;
```

--------------------------
### BROTLI_MAX_WINDOW_BITS
**[zlib.constants](zlib.md#constants).BROTLI_MAX_WINDOW_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_MAX_WINDOW_BITS = 24;
```

--------------------------
### BROTLI_MIN_INPUT_BLOCK_BITS
**[zlib.constants](zlib.md#constants).BROTLI_MIN_INPUT_BLOCK_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_MIN_INPUT_BLOCK_BITS = 16;
```

--------------------------
### BROTLI_MIN_QUALITY
**[zlib.constants](zlib.md#constants).BROTLI_MIN_QUALITY (brotli)**

```JavaScript
const zlib_constants.BROTLI_MIN_QUALITY = 0;
```

--------------------------
### BROTLI_MIN_WINDOW_BITS
**[zlib.constants](zlib.md#constants).BROTLI_MIN_WINDOW_BITS (brotli)**

```JavaScript
const zlib_constants.BROTLI_MIN_WINDOW_BITS = 10;
```

--------------------------
### BROTLI_MODE_FONT
**[zlib.constants](zlib.md#constants).BROTLI_MODE_FONT (brotli)**

```JavaScript
const zlib_constants.BROTLI_MODE_FONT = 2;
```

--------------------------
### BROTLI_MODE_GENERIC
**[zlib.constants](zlib.md#constants).BROTLI_MODE_GENERIC (brotli)**

```JavaScript
const zlib_constants.BROTLI_MODE_GENERIC = 0;
```

--------------------------
### BROTLI_MODE_TEXT
**[zlib.constants](zlib.md#constants).BROTLI_MODE_TEXT (brotli)**

```JavaScript
const zlib_constants.BROTLI_MODE_TEXT = 1;
```

--------------------------
### BROTLI_OPERATION_EMIT_METADATA
**[zlib.constants](zlib.md#constants).BROTLI_OPERATION_EMIT_METADATA (brotli)**

```JavaScript
const zlib_constants.BROTLI_OPERATION_EMIT_METADATA = 3;
```

--------------------------
### BROTLI_OPERATION_FINISH
**[zlib.constants](zlib.md#constants).BROTLI_OPERATION_FINISH (brotli)**

```JavaScript
const zlib_constants.BROTLI_OPERATION_FINISH = 2;
```

--------------------------
### BROTLI_OPERATION_FLUSH
**[zlib.constants](zlib.md#constants).BROTLI_OPERATION_FLUSH (brotli)**

```JavaScript
const zlib_constants.BROTLI_OPERATION_FLUSH = 1;
```

--------------------------
### BROTLI_OPERATION_PROCESS
**[zlib.constants](zlib.md#constants).BROTLI_OPERATION_PROCESS (brotli)**

```JavaScript
const zlib_constants.BROTLI_OPERATION_PROCESS = 0;
```

--------------------------
### BROTLI_PARAM_DISABLE_LITERAL_CONTEXT_MODELING
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_DISABLE_LITERAL_CONTEXT_MODELING (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_DISABLE_LITERAL_CONTEXT_MODELING = 4;
```

--------------------------
### BROTLI_PARAM_LARGE_WINDOW
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_LARGE_WINDOW (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_LARGE_WINDOW = 6;
```

--------------------------
### BROTLI_PARAM_LGBLOCK
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_LGBLOCK (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_LGBLOCK = 3;
```

--------------------------
### BROTLI_PARAM_LGWIN
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_LGWIN (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_LGWIN = 2;
```

--------------------------
### BROTLI_PARAM_MODE
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_MODE (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_MODE = 0;
```

--------------------------
### BROTLI_PARAM_NDIRECT
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_NDIRECT (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_NDIRECT = 8;
```

--------------------------
### BROTLI_PARAM_NPOSTFIX
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_NPOSTFIX (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_NPOSTFIX = 7;
```

--------------------------
### BROTLI_PARAM_QUALITY
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_QUALITY (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_QUALITY = 1;
```

--------------------------
### BROTLI_PARAM_SIZE_HINT
**[zlib.constants](zlib.md#constants).BROTLI_PARAM_SIZE_HINT (brotli)**

```JavaScript
const zlib_constants.BROTLI_PARAM_SIZE_HINT = 5;
```

