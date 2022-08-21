  [MMIO]    | repeat size | description
------------|-------------|----------------
 0xbf560000 |             | I2C 0
 0xbf570000 |             | I2C 1
 0xbf158000 |             | I2C 2
 0xbf15c000 |             | I2C 3
 0xbf580000 |             | I2C 4


## Registers

 offset | type  | name | description
--------|-------|------|-----------------------------
  0x04  |  u8   |      | status register
  0x08  |  u8   |      | data write register
  0x0c  |  u8   |      | data read register
  0x10  |  u8   |      |
  0x14  |  u8   |      | command/status register


### 0x04: status register

 bit | mask | R/W   | description
-----|------|-------|-----------------------------
  5  | 0x20 | read  | some kind of error
  7  | 0x80 | read  | some kind of error

### 0x14: command register

 bit | mask | R/W   | description
-----|------|-------|-----------------------------
  2  | 0x04 | write | set on some i2c reads
  2  | 0x04 | read  | command is done
  4  | 0x10 | write | do a read
  5  | 0x20 | write | do a write
  6  | 0x40 | write | stop
  7  | 0x80 | write | set on some i2c writes, perhaps to cause a start condition?
