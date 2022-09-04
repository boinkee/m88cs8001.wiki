  [MMIO]    | description
------------|------------------------
 0xbf540000 | UART 0
 0xbf550000 | UART 0

[MMIO]: ./Memory-map


## Registers

 offset | type  | name       | description
--------|-------|------------|------------------------------------------------------
 0x0008 | u16   | UNK8       |
 0x0010 | u16   | TXSTAT     | transmit status bits
 0x0014 | u16   | RXLVL      | receive FIFO level
 0x0018 | u16   | BAUDDIV    | clock divisor, integer part
 0x001c | u16   | BAUDFRAC   | clock divisor, fractional part (in steps of 1/16)
 0x0100 | u16   | TX         | transmit data register
 0x0200 | u16   | RX         | receive data register


### 0x0010: TXSTAT

 bit  | mask | description
------|------|-----------------------------------------------------------------
  6   | 0x40 | if set, the transmit FIFO is full


### 0x0014: RXLVL

This register contains the RX FIFO level. It goes up to 64.
