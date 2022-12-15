  [MMIO]    | length  | description
------------|---------|------------------------
 --         |  --     | `Status` and `Cause` registers
 0xbf100000 |  0x200  | Interrupt controller

[MMIO]: ./Memory-map

Interrupts are handled through MIPS's usual `Status` and `Cause` registers as
well as an CPU-external interrupt controller that handles for 48 IRQ lines
(there would be space for 64).

The external interrupt controller's MMIO block also controls four timers and a
watchdog.


## Status & Cause

The `Status[IM7-0]` and `Cause[IP7-0]` bits indicate the interrupts enabled/present on the CPU.
They are used as follows:

 bit    | mask  | description
--------|-------|-------------------------------------------------------------------
  0     | 0x01  | unknown
  1     | 0x02  | unknown
  2     | 0x04  | --
  3     | 0x08  | --
  4     | 0x10  | external interrupt controller
  5     | 0x20  | MIPS performance counter (`PerfCnt`)
  6     | 0x40  | MIPS timer (`Count` / `Compare`)
  7     | 0x80  | --

## External interrupt controller

 offset | type  | name       | description
--------|-------|------------|------------------------------------------------------
 0x0000 | u32   | MODE_0     | mode (irq 0-7)
 0x0004 | u32   | MODE_1     | mode (irq 8-15)
 0x0008 | u32   | MODE_2     | mode (irq 16-23)
 0x000c | u32   | MODE_3     | mode (irq 24-31)
 0x0010 | u32   | MODE_4     | mode (irq 32-39)
 0x0014 | u32   | MODE_5     | mode (irq 40-47)
 0x0060 | u32   | MASK_LO    | interrupt mask (irq 0-31)
 0x0064 | u32   | MASK_HI    | interrupt mask (irq 32-47)
 0x0068 | u32   | CAUSE      | irq cause number
 0x006c | u32   | ACK        | write 1, read until 0, to clear the previous interrupt cause
 0x0080 | u32   | TMR0_PERIOD| timer 0 period
 0x0084 | u32   | TMR1_PERIOD| timer 1 period
 0x0088 | u32   | TMR2_PERIOD| timer 2 period
 0x008c | u32   | TMR2_PERIOD| timer 3 period
 0x0090 | u32   | TMR0_FOO   |
 0x0094 | u32   | TMR1_FOO   |
 0x0098 | u32   | TMR2_FOO   |
 0x009c | u32   | TMR3_FOO   |
 0x00a0 | u32   | TMR_MASK   | timer mask
 0x0100 | u32   | WDT_PERIOD | watchdog timer period
 0x0104 | u32   | WDT_PASSWD | write 0x12345678 to allow writes to 0x0108 to take effect
 0x0108 | u32   | WDT_ENABLE | write 1 to enable watchdog reboot
 0x010c | u32   | WDT_FOO    |
 0x0114 | u32   |            |
 0x0118 | u32   |            |


### MODE (0x00 - 0x14)

- 4 bits per IRQ line, thus 8 lines per 32-bit register
  - 3 bits actually used (mask `0b0111`)
  - common values:
    - 1
    - 3


### TMR_MASK (0xa0)

 bit  | mask       | description
------|------------|------------------------------------------------
 0,1  | 0x00000003 | timer 0 enabled
 4,5  | 0x00000030 | timer 1 enabled
 8,9  | 0x00000300 | timer 2 enabled
12,13 | 0x00003000 | timer 3 enabled
16,20 | 0x00110000 | always masked off when writing to the register

## External interrupts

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


## References

- [MIPS 24K manual](https://s3-eu-west-1.amazonaws.com/downloads-mips/documents/MD00355-2B-24KPRG-PRG-04.63.pdf)
