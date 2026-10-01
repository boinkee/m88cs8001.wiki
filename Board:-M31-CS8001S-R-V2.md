# Board: M31-CS8001S-R-V2
## Used in:
* ROSE CRYSTAL
* MICRA TURBO HD
* KYOTO KY-2125
* ElectroMaster Link
* MATRIX X1
* and many more... (I suppose)

This board has many variants with the same board name.
Below info is taken from ElectroMaster Link board.
<br>
![ElectroMaster Link board](cs8001s-mb.jpg)
<br>
# General specifications

* 32 Mb (4 MB) Winbond 25Q32JVS1Q 1925
* 256 Mb or 512 Mb (32 MB or 64 MB) Dram (assumed)
* One IR port (MiniUSB)
* Two USB ports
* One HDMI interface
* One AV interface
* One LNB input
* 12v DC in (1.2amps)
* 3.5mm 5v UART

## Uart pins
* Although some may read RS232, it is UART. 
* Voltage is 5v and if you use 3v3 you may not be able to send data.
* 1st pin (upper): GND connecting gnd here is necessary or you'll get pure garbage
* 2nd pin (middle): TX pin
* 3rd pin (lower): RX (say to your multimeter this aint gnd)
* Put your uart device to 5V or you will not be able to send data.


