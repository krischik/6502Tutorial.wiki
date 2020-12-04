# Ben Eater 6502 Kit — Day 13 – Macro Assembler

![2.jpeg](https://files.peakd.com/file/peakd-hive/krischik/tg6dDLfe-2.jpeg)

Up until now programming was done in hex code. Which is quite cumbersome and error prone. It's time to switch to more powerful tools. But first I have to repair EEPROM. I pulled the chip out a little to enthusiastically.

<center>![1.jpeg](https://files.peakd.com/file/peakd-hive/krischik/t4pqqf3f-1.jpeg)
Lost one of it's feed</center>

I'm just not a flawlessly perfect as Ben Eater is. Good that I already ordered some spare EEPROMs so this one only has to arrive until the spare EEPROMs arrive.

</center>![3.jpeg](https://files.peakd.com/file/peakd-hive/krischik/2W53lMR1-3.jpeg)
Attach a wire to replace the missing pin</center>

<center>![4.jpeg](https://files.peakd.com/file/peakd-hive/krischik/J6x3fOz7-4.jpeg)
Soldering the wire</center>

<center>![5.jpeg](https://files.peakd.com/file/peakd-hive/krischik/4zh5hxSp-5.jpeg)
Cut the wire to the desired length.</center>

Now that the EEPROM is repaired we can develop the program to running light for the LEDs. I have decided to use the macro assembler from the [CC65](https://cc65.github.io/) toolchain which is a little more powerful but comes at the cost of needing a little extra configuration.

## Linker

The CC65 toolchain consists of a C compiler, a macro assembler and a linker. The latter needs to know the memory layout of the destination computer. With the extended memory management I implemented the memory layout looks like this:

```cfg
MEMORY
{
   ZP:  file = "", start = $0000, size = $0100;
   STACK: file = "", start = $0100, size = $0100;
   RAM: file = "", start = $0200, size = $7A00;
   IO:  file = "", start = $7C00, size = $0400,
   ROM: file = %O, start = $8000, size = $7FFA, fill = yes, fillval = $EA;
   BRKINFO: file = %O, start = $FFFA, size = $0006, fill = yes, fillval = $00;
}

SEGMENTS
{
   ZEROPAGE: load = ZP, type = rw;
   DATA: load = RAM, type = rw;
   CODE: load = ROM, type = ro;
   RODATA: load = ROM, type = ro;
   HEADER: load = BRKINFO, type = ro;
}
```

Note that only the ROM and BRKINFO are written to the output file.

## Macro Assembler

In return for the little extra work you get a powerful macro assembler and even a C compiler. But I won't use the latter. Using a macro assembler I can save myself code duplication. Which is not yet a problem right now but will be in future. So here the totally over engineered macro assembler code:

```asm_ca65
ORB     =     $7F00
DDRB     =     $7F02

NMIB     =     $FFFA
RESB     =     $FFFC
IRQB     =     $FFFE

;;
;   Set VIA data directon register B
;
.macro     Set_B   Value
.ifnblank     Value
    LDA     Value
.endif
    STA     DDRB
.endmacro

;;
;   Set VIA output register B
;
.macro     Out_B   Value
.ifnblank     Value
    LDA     Value
.endif
    STA     ORB
.endmacro

;;
;   Logical rotate right accumulator
;
.macro     L_ROR
.local     Skip
    LSR
    BCC     Skip
    ORA     #$80
Skip:
.endmacro

.segment    "CODE"

Do_RES:     Set_B   #$FF
    Out_B   #$50

Loop:     L_ROR
    Out_B
    BRA     Loop

Do_NMI:     RTI

Do_IRQ:     RTI

.segment    "HEADER"
.word     Do_NMI
.word     Do_RES
.word     Do_IRQ
```
If you look closely you will notice that I don't use the ROR command. Instead I use an L_ROR macro. The macro does a logical rotate right (without carry) so there are always two LED lit.

<center>![6.jpeg](https://files.peakd.com/file/peakd-hive/krischik/AvSegyIS-6.jpeg)
Write the program into the EEPROM</center>

And here a few pictures of the running program:

![7.jpeg](https://files.peakd.com/file/peakd-hive/krischik/RXRW1fKx-7.jpeg)

![8.jpeg](https://files.peakd.com/file/peakd-hive/krischik/tTATZ7fj-8.jpeg)

![9.jpeg](https://files.peakd.com/file/peakd-hive/krischik/CDoEycac-9.jpeg)

![10.jpeg](https://files.peakd.com/file/peakd-hive/krischik/iWHp6B1w-10.jpeg)

![11.jpeg](https://files.peakd.com/file/peakd-hive/krischik/GkNsIZL0-11.jpeg)

-----

You find the source code for the program with [makefile]https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Rotate_LED/Makefile), [linker configuration file](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Rotate_LED/src/main/cfg/rom.cfg) and [assembler source code](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Rotate_LED/src/main/asm/Rotate_LED.s) on GitLab: [6502Tutorial — Tools/Create_LED](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Rotate_LED)

-----

https://www.youtube.com/watch?v=oO8_2JJV0B4

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware assembler -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Assembler -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
