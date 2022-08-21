  [MMIO]    | repeat size | description
------------|-------------|----------------
 0xbf128000 | 0x400       | ????
 0xbf140000 |  0x40       | ??
 0xbf157000 | 0x400       | ??
 0xbf440000 | 0x100       | ????
 0xbf441000 | 0x200       | Framebuffer configuration
 0xbf442000 | 0x100       | ????
 0xbf443000 | 0x100       | ????
 0xbf450000 | 0x200       | ????
 0xbf460000 | 0x200       | ????
 0xbf470000 | 0x100       | ????
 0xbf480000 | 0x200       | ????
 0xbf510000 |  0x40       | ????
 0xbf5d0000 | 0x400       | HDMI registers



## 0xbf441000: Framebuffer configuration

 reg      | value    | description
----------|----------|-----------------------------------------------
0xbf44101c|0x0043cb08| shifted chroma base address (0x021e5840)
0xbf441020|0x003fcefc| shifted luma base address (0x01fe77e0)
