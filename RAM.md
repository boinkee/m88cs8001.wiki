There are different kinds of RAM.

 addr    |  size            | description/comments
---------|------------------|---------------------
9e000000 | 0x400000 (4 MiB) | presumably on-die RAM. boot0 (ROM) loads boot1 there (usually from SPI flash)
9e400000 | 0x400000 (4 MiB) | alias of 9e000000
9e800000 | ??               | all-zeroes possibly not RAM, but the cache plays along


# 9e000000: on-die RAM?

- Contains boot1 image
- Writes seem to be discarded
