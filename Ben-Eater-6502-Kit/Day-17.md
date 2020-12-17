# Ben Eater 6502 Kit — Day 17 – Using subroutines to make the Hello World even more compact!

![6.jpeg](https://files.peakd.com/file/peakd-hive/krischik/DfYHC8WX-6.jpeg)

Now we have some RAM we have stack and can use subroutines to make the program more compact. I already used macros and include files so I can just rewrite the macros and both programs, the one with repeated calls and the one with a loop, will benefit from just one change:

```asm_ca65
.scope      LCD

E           =           %10000000
RW          =           %01000000
RS          =           %00100000

.pushseg
.segment    "CODE"

;;
;   Send Data to LCD display
;
.proc     Control
    VIA_Out_B
    VIA_Out_A #0   ; Clear RS, RW, E bits
    VIA_Out_A #LCD::E   ; Set E bit to send instruction
    VIA_Out_A #0   ; Clear E bit
    RTS
.endproc

.macro     LCD_Control Instruction
    LDA  Instruction
    JSR  LCD::Control
.endmacro

;;
;   Send Data to LCD display
;
.proc     Data
    VIA_Out_B
    VIA_Out_A #LCD::RS  ; Set RS, Clear RW, E bits
    VIA_Out_A #(LCD::RS | LCD::E) ; Set E bit to send data
    VIA_Out_A #LCD::RS  ; Clear E bit
    RTS
.endproc

.macro     LCD_Data Character
    LDA  Character
    JSR  LCD::Data
.endmacro

.popseg
.endscope
```

Note how I keep the macros compatible so there are no changes needed to the actual programs. I also use some of the more advanced features of the [CA65 assembler](https://cc65.github.io/doc/ca65.html) like procedures (`.proc`), modules (`.scope`) and segmented relocatable code (`.segment`). The result:

| Loop | Procedure | Size      |
|------|-----------|-----------|
| ❌   | ❌        | 342 bytes |
| ✅   | ❌        | 135 bytes |
| ❌   | ✅        | 133 bytes |
| ✅   | ✅        |  84 bytes |

<center>![5.jpeg](https://files.peakd.com/file/peakd-hive/krischik/OOUxnomC-5.jpeg)
Program running</center>

If you wonder about the knife on many of the pictures: It's the [SOG kilowatt](https://sogknives.com/kilowatt-1/). A wire stripping knife for electricians. The best I ever had. I also use it the gently pry the ROM gently from the breadboard.

But no matter how gentle I pry the ROM, it's already in a very sad state. To anyone doing the project i would suggest to get a high quality [DIL socket](https://en.wikipedia.org/w/index.php?title=DIL_socket) to protect the ROM. have ordered one, as well as a few spare EEPROMs.

-----

https://www.youtube.com/watch?v=omI0MrTWiMU

-----

You find the   [source code for the macros](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Library/LCD.inc) on GitLab: [6502Tutorial — Kit/Library](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Library)
<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware assembler -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Assembler -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
