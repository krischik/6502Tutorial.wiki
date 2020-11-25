# Ben Eater 6502 Kit — Day 16 – Improved Memory Management Unit

Ben Eater used a single SN74H00N 4×2 NAND chip as memory management unit which decoded 3 address lines (A13 … A15).

<center>![MMUoriginal.png](https://files.peakd.com/file/peakd-hive/krischik/6WvF2T30-MMU-original.png)</center>

This saves integrated circuits but has a few drawbacks and quirks:

1. The VIA uses up 8kb of memory
2. 8kb of memory is unused
3. Only half the 32kb of RAM are usable
4. Write operations to the VIA are also written to the RAM

Im not doing anything about the latter. It's not that unusual as the C64 did something similar. Speaking of the old 8bit day: All systems I know of used only 256 byte of address space for any I/O chip. So that's the goal I have set myself:

<center>![MMU.png](https://files.peakd.com/file/peakd-hive/krischik/hoSSNzoy-MMU.png)
Improvement planned</center>

In order to get the VIA usage below 256 bytes 8 address (A8 … A15) lines need to be decoded. This can be done with an SN74LS21N 2×4 AND. The circuit I came up with looks like this:

<center>![MMUimproved.png](https://files.peakd.com/file/peakd-hive/krischik/OazRSgGx-MMU-improved.png)
Improved memory management unit</center>

It's pretty simple a straightforward and I was even able to save one of the NAND gates. Only problem is that the SN74LS21N is not one of the common circuits. Next step is to actually wire up:

<center>![1.jpeg](https://files.peakd.com/file/peakd-hive/krischik/BYWGG0A3-1.jpeg)
Plug the RAM in</center>

<center>![2.jpeg](https://files.peakd.com/file/peakd-hive/krischik/yOAg6FH4-2.jpeg)
Intermediate MMU with temporary wiring</center>

<center>![3.jpeg](https://files.peakd.com/file/peakd-hive/krischik/VamM0JgM-3.jpeg)
Lots of wires</center>

<center>![4.jpeg](https://files.peakd.com/file/peakd-hive/krischik/koA2J7VT-4.jpeg)
Address bus and data bus wired up</center>

<center>![1 Kopie.jpeg](https://files.peakd.com/file/peakd-hive/krischik/7IiZFlH4-120Kopie.jpeg)
Everything done.</center>

-----

https://www.youtube.com/watch?v=i_wrxBdXTgM

-----

https://www.youtube.com/watch?v=i_wrxBdXTgM

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Assembler -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
