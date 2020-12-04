# Ben Eater 6502 Kit — Day 14 – Add display and print “Hello, World!”

![1.jpeg](https://files.peakd.com/file/peakd-hive/krischik/ouKTOgeu-1.jpeg)

The computer is coming along nicely. Next a Display is added to the system.

</center>![2.jpeg](https://files.peakd.com/file/peakd-hive/krischik/ZM7EH4dq-2.jpeg)
Adding power</center>

</center>![3.jpeg](https://files.peakd.com/file/peakd-hive/krischik/LsGuySMM-3.jpeg)
Close up</center>

The display hangs a bit over the side of the board as the SN74LS21 takes up some extra space. But already I only need only 2kb of address space instead of 8kb like the Ben Eater original.

</center>![4.jpeg](https://files.peakd.com/file/peakd-hive/krischik/JRo0vUiC-4.jpeg)
Add data and control lines</center>

</center>![5.jpeg](https://files.peakd.com/file/peakd-hive/krischik/5Xhz1pBG-5.jpeg)
Layout the connection.</center>

</center>![6.jpeg](https://files.peakd.com/file/peakd-hive/krischik/d5OsfowP-6.jpeg)
Display a H</center>

Thanks to the macro assembler the source code is a lot shorter then the version from Ben Eater. One could probably shorten it further but I'm into over engineering.

![7.jpeg](https://files.peakd.com/file/peakd-hive/krischik/53Vwv948-7.jpeg)

```asm_ca65
.listbytes  16
.pagelength 66
.case     +

;;
; VIA register
;
.segment    "VIA"
.scope     VIA
IORB     =  $7F00   ; Output Register "B" Input Register "B"
IORA     =  $7F01   ; Output Register "A" Input Register "A"
DDRB     =  $7F02   ; Data Direction Register "B"
DDRA     =  $7F03   ; Data Direction Register "A"
T1C_L     =  $7F04   ; T1 Low-Order
T1C_H     =  $7F05   ; T1 High-Order Counter
T1L_L     =  $7F06   ; T1 Low-Order Latches
T1L_H     =  $7F07   ; T1 High-Order Latches
T2C_L     =  $7F08   ; T2 Low-Order
T2C_H     =  $7F09   ; T2 High-Order Counter
SR     =  $7F0A   ; Shift Register
ACR     =  $7F0B   ; Auxiliary Control Register
PCR     =  $7F0C   ; Peripheral Control Register
IFR     =  $7F0D   ; Interrupt Flag Register
IER     =  $7F0E   ; Interrupt Enable Register
RA     =  $7F0F   ; Same as Reg 1 except no "Handshake"

;;
;   Set VIA data direction register A
;
.macro     Set_A Value
    LDA  Value
    STA  VIA::DDRA
.endmacro

;;
;   Set VIA data direction register B
;
.macro     Set_B Value
    LDA  Value
    STA  VIA::DDRB
.endmacro

;;
;   Set VIA output register A
;
.macro     Out_A Value
    LDA  Value
    STA  VIA::IORA
.endmacro

;;
;   Set VIA output register B
;
.macro     Out_B Value
    LDA  Value
    STA  VIA::IORB
.endmacro

.endscope

;;
; LCD Display
;
.scope LCD
E     =  %10000000
RW     =  %01000000
RS     =  %00100000

;;
;   Send Data to LCD display
.macro     Control_LCD Instruction
    Out_B Instruction
    Out_A #0   ; Clear RS, RW, E bits
    Out_A #LCD::E   ; Set E bit to send instruction
    Out_A #0   ; Clear E bit
.endmacro

;;
;   Send Data to LCD display
.macro     Data_LCD Data
    Out_B Data
    Out_A #LCD::RS  ; Set RS, Clear RW, E bits
    Out_A #(LCD::RS | LCD::E) ; Set E bit to send data
    Out_A #LCD::RS  ; Clear E bit
.endmacro

.endscope

.segment    "CODE"

Do_RES:     Set_A #%11100000  ; Set top 3 pin as output
    Set_B #%11111111  ; Set all pins as output

    Control_LCD #%00111000  ; Set 8-bit mode; 2 line display; 5×8 font
    Control_LCD #%00001110  ; Display in; cursor on; blink off
    Control_LCD #%00000110  ; Increment and shift cursor; don't shift display
    Control_LCD #%00000001  ; Clear Display

    Data_LCD #'H'   ; Send character 'H' to display
    Data_LCD #'e'   ; Send character 'e' to display
    Data_LCD #'l'   ; Send character 'l' to display
    Data_LCD #'l'   ; Send character 'l' to display
    Data_LCD #'o'   ; Send character 'o' to display
    Data_LCD #','   ; Send character ',' to display
    Data_LCD #' '   ; Send character ' ' to display
    Data_LCD #'W'   ; Send character 'W' to display
    Data_LCD #'o'   ; Send character 'o' to display
    Data_LCD #'r'   ; Send character 'r' to display
    Data_LCD #'l'   ; Send character 'l' to display
    Data_LCD #'d'   ; Send character 'd' to display
    Data_LCD #'!'   ; Send character '!' to display

    STP     ; Stop Processor

Do_NMI:     RTI

Do_IRQ:     RTI

.segment    "HEADER"
.word     Do_NMI
.word     Do_RES
.word     Do_IRQ
```

![8.jpeg](https://files.peakd.com/file/peakd-hive/krischik/1kBJkMg1-8.jpeg)
![9.jpeg](https://files.peakd.com/file/peakd-hive/krischik/AILtx5GS-9.jpeg)

-----

You find the source code for the program with [makefile](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros/Makefile), [linker configuration file](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Library/cfg/rom.cfg) and [assembler source code](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros/src/main/asm/Hello_World.s) on GitLab: [6502Tutorial — Tools/Create_LED](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros)

-----

https://www.youtube.com/watch?v=oO8_2JJV0B4

-----

You find the source code for the program with [makefile](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros/Makefile), [linker configuration file](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Library/cfg/rom.cfg) and [assembler source code](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros/src/main/asm/Hello_World.s) on GitLab: [6502Tutorial — Tools/Create_LED](https://gitlab.com/krischik/6502Tutorial/-/blob/develop/Kit/Hello_World/Using_Macros)

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware assembler -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Assembler -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
