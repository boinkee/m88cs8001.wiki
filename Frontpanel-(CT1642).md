Strings in the firmware hint at some devices that have a frontpanel based on
the Shenzhen Coretech CT1642 controller.

## GPIO

 GPIO  |  description
-------|-----------------------------
 0x46  | clock
 0x47  | data
 0x0b  | botton input


## Protocol

CT1642 acts as an 18-bit shift register, into which the following bits are shifted,
LSB (bit 0) first.

 bit     | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 |  9 |  8 |  7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
---------|----|----|----|----|----|----|----|----|----|----|----|---|---|---|---|---|---|---
function | Q9 | Q8 | Q7 | Q6 | Q5 | Q4 | Q3 | Q2 | -- | -- | -- | --| --| --| C4| C3| C2| C1


## References

- [Coretech website (archive copy)](https://web.archive.org/web/20100405100944/http://www.coretechic.com/)
- [Datasheet](https://datasheetspdf.com/pdf-file/1267219/Coretech/CT1642/1)
- [Arduino library](https://github.com/arkroan/CT1642)
