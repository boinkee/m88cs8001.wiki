## Load addresses

 partition   | load address
-------------|---------------------------------------------
 booloader   | `0x9e800000` (raw from offset 0 to 0x10000)
 demo        | `0x80008000` (decompressed)
 img         | `0x80200000` (decompressed)
 av_cpu      | `0x83e10000` (decompressed)


## Gaining Code Execution

- Compress MIPS code with LZMA (format "alone"/"lzma")
  - Make sure the "uncompressed size" field is set (unforuntately some
    tools/libraries don't do this)
- Write LZMA stream somewhere
- Adjust offset/size of "demo" partition

## av_cpu header

The `av_cpu` image consists of a 16-byte header followed by LZMA-Compressed
data.

 offset | example     | value      | description
--------|-------------|------------|---------------------
   0    |`4a 72 04 00`| 291402     | size of partition minus 12
   4    |`00 00 e1 83`| 0x83e10000 | load target?
   8    |`00 00 e1 83`| 0x83e10000 | jump target
  12    |`00 04 72 46`| 291398     | size of compressed data
  16    |`5d 00 00...`|            | compressed data

## malloc internals

For every allocated chunk at address p, we have the following structure:

 address | type    | description
---------|---------|----------------------------------------
 p - 8   |  u32    | allocation size
 p - 4   |  u32    | flags


## References

- [parse-parttable.py script](https://github.com/neuschaefer/m88cs8001/blob/main/tools/parse-parttable.py)
  to list and extract flash partitions
- [patch.py script](https://github.com/neuschaefer/m88cs8001/blob/main/tools/patch.py) to patch flash partitions
