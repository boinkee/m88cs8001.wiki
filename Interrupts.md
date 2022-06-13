  [MMIO]    | description
------------|------------------------
 0xbf100000 | Interrupt controller

[MMIO]: ./Memory-map


## Registers

 offset | type  | name       | description
--------|-------|------------|------------------------------------------------------
 0x0000 | u32   | FOO_0      | foo (irq 0-7)
 0x0004 | u32   | FOO_1      | foo (irq 8-15)
 0x0008 | u32   | FOO_2      | foo (irq 16-23)
 0x000c | u32   | FOO_3      | foo (irq 24-31)
 0x0010 | u32   | FOO_4      | foo (irq 32-39)
 0x0014 | u32   | FOO_5      | foo (irq 40-47)
 0x0060 | u32   | MASK_LO    | interrupt mask (irq 0-31)
 0x0064 | u32   | MASK_HI    | interrupt mask (irq 32-63)
 0x0068 | u32   | CAUSE      | irq cause number
 0x006c | u32   |            | write 1, read until 0
 0x0080 | u32   | TMR0_RATE  | timer 0 rate
 0x0084 | u32   | TMR1_RATE  | timer 1 rate
 0x0088 | u32   | TMR2_RATE  | timer 2 rate
 0x008c | u32   | TMR2_RATE  | timer 3 rate
 0x0090 | u32   | BAR_0      |
 0x0094 | u32   | BAR_1      |
 0x0098 | u32   | BAR_2      |
 0x009c | u32   | BAR_3      |
 0x00a0 | u32   |            | some kind of mask


## Interrupts

 irq  | description
------|-----------------------------------------------------
   0  | timer 0
   1  | timer 1
   2  | timer 2
   3  | timer 3
  14  | JPEG decoder
  23  | GPIO
  26  | UART 0
  27  | UART 1
  28  | I2C 0
  30  | USB 0
  31  | USB 1
  36  | I2C 1, I2C 3
  37  | I2C 4
  38  | I2C 2
  39  | 
  40  | concerto
