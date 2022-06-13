  [MMIO]    | description
------------|------------------------
 0xbf540000 | UART 0
 0xbf550000 | UART 0

[MMIO]: ./Memory-map


## Registers

 offset | type  | name       | description
--------|-------|------------|------------------------------------------------------
 0x0008 | u16   | UNK8       | transmit status bits
 0x0014 | u16   | UNK14      | receive FIFO level (?)
 0x0100 | u16   | TX         | transmit data register
 0x0200 | u16   | RX         | receive data register


### UNK8

 bit  | mask | description
------|------|-----------------------------------------------------------------
  6   | 0x40 | if set, the transmit FIFO is full
