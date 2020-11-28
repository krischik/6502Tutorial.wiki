# Ben Eater 6502 Kit — Day 10 – Attach ROM to CPU

![1.jpeg](https://files.peakd.com/file/peakd-hive/krischik/21hwBpsM-1.jpeg)

After I checked the CPU by hardcoding a `NOP` operation with 8 1kΩ resistors the next step is adding a ROM to for the future programs. Or better an EEPROM (electrical erasable read only memory). I already filled the ROM with `NOP` in [Ben Eater 6502 Kit — Day 8](https://peakd.com/hive-175254/@krischik/ben-eater-6502-kit-day-8). All I need to do is attach the ROM. Which is quite a bit of work:

<center>![2.jpeg](https://files.peakd.com/file/peakd-hive/krischik/lla97pGP-2.jpeg)
Placing the ROM and the NAND chip</center>

All memory added to a computer need a memory management unit to generate the chip select signals o the correct chip is activated. This project uses a simple 4×2 NAND to do the job. Mind you, I have an 2×4 AND and 1×8 NAND as well to make it more sophisticated.

<center>![3.jpeg](https://files.peakd.com/file/peakd-hive/krischik/n1MGwMJa-3.jpeg)
Connect the chip select.</center>

<center>![4.jpeg](https://files.peakd.com/file/peakd-hive/krischik/IXxOzAtG-4.jpeg)
Connect the first address bus line</center>

The placement of the address lines on the AT28C256 is rather chaotic. 

<center>![6.jpeg](https://files.peakd.com/file/peakd-hive/krischik/tSRXne26-6.jpeg)
Finished with the address lines</center>

<center>![8.jpeg](https://files.peakd.com/file/peakd-hive/krischik/N7Cdmlba-8.jpeg)
Added the data lines</center>

<center>![10.jpeg](https://files.peakd.com/file/peakd-hive/krischik/I6xVwC03-10.jpeg)
Attached the Arduino</center>

After attaching the ROM I tested the CPU. The result was as expected: After the reset sequence the CPU started execution at EAEA₁₆ as described in the video.

-----

https://www.youtube.com/watch?v=yl8vPW5hydQ

-----

You find the full source code with makefiles, project files and everything on GitLab: [6502Tutorial — Tools/Create_NOP](https://gitlab.com/krischik/6502Tutorial/-/tree/develop/Tools/Create_NOP)

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware computerscience -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Computing -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
