# Formated

|mnemonic |Alias | Destription                                          |Flags affected |
|---------|------|------------------------------------------------------|---------------|
| ADC     |      |Add With Carry                                        |n,v,z,c        |
| AND     |      |AND Accumulator With Memory                           |n,z            |
| ASL     |      |Accumulator or Memory Shift Left                      |n,z,c          |
| BCC     |BLT   |Branch if Carry Clear                                 |none           |
| BCS     |BGE   |Branch if Carry Set                                   |none           |
| BEQ     |      |Branch if Equal                                       |none           |
| BIT     |      |Test Bits                                             |z (immediate mode) n,v,z (non-immediate modes)         |
| BMI     |      |Branch if Minus                                       |none           |
| BNE     |      |Branch if Not Equal                                   |none           |
| BPL     |      |Branch if Plus                                        |none           |
| BRA     |      |Branch Always                                         |none           |
| BRK     |      |Break                                                 |b,i (6502) b,d,i (65C02/65816 Emulation) d,i (65816 Native)            |
| BRL     |      |Branch Long Always                                    |none           |
| BVC     |      |Branch if Overflow Clear                              |none           |
| BVS     |      |Branch if Overflow Set                                |none           |
| CLC     |      |Clear Carry           |c                              |
| CLD     |      |Clear Decimal Mode Flag                               |d              |
| CLI     |      |Clear Interrupt Disable Flag                          |i              |
| CLV     |      |Clear Overflow Flag                                   |v              |
| CMP     |      |Compare Accumulator With Memory                       |n,z,c          |
| COP     |      |Co-Processor Enable                                   |d,i            |
| CPX     |      |Compare Index Register X with Memory                  |n,z,c          |
| CPY     |      |Compare Index Register Y with Memory                  |n,z,c          |
| DEC     |      |Decrement                                             |n,z            |
| DEX     |      |Decrement Index Register X                            |n,z            |
| DEY     |      |Decrement Index Register Y                            |n,z            |
| EOR     |      |Exclusive-OR Accumulator with Memory                  |n,z            |
| INC     |      |Increment                                             |n,z            |
| INX     |      |Increment Index Register X                            |n,z            |
| INY     |      |Increment Index Register Y                            |n,z            |
| JMP     |JML   |Jump                                                  |none           |
| JSR     |JSL   |Jump to Subroutine                                    |none           |
| LDA     |      |Load Accumulator from Memory                          |n,z            |
| LDX     |      |Load Index Register X from Memory                     |n,z            |
| LDY     |      |Load Index Register Y from Memory                     |n,z            |
| LSR     |      |Logical Shift Memory or Accumulator Right             |n,z,c          |
| MVN     |      |Block Move Negative                                   |none  Registers: X,Y,C         |
| MVP     |      |Block Move Positive                                   |none  Registers: X,Y,C         |
| NOP     |      |No Operation                                          |none           |
| ORA     |      |OR Accumulator with Memory                            |n,z            |
| PEA     |      |Push Effective Absolute Address                       |none           |
| PEI     |      |Push Effective Indirect Address                       |none           |
| PER     |      |Push Effective PC Relative Indirect Address           |none           |
| PHA     |      |Push Accumulator                                      |none           |
| PHB     |      |Push Data Bank Register                               |none           |
| PHD     |      |Push Direct Page Register                             |none           |
| PHK     |      |Push Program Bank Register                            |none           |
| PHP     |      |Push Processor Status Register                        |none           |
| PHX     |      |Push Index Register X                                 |none           |
| PHY     |      |Push Index Register Y                                 |none           |
| PLA     |      |Pull Accumulator                                      |n,z            |
| PLB     |      |Pull Data Bank Register                               |n,z            |
| PLD     |      |Pull Direct Page Register                             |n,z            |
| PLP     |      |Pull Processor Status Register                        |n,z            |
| PLX     |      |Pull Index Register X                                 |n,z            |
| PLY     |      |Pull Index Register Y                                 |n,z            |
| REP     |      |Reset Processor Status Bits                           |all except b per operand               |
| ROL     |      |Rotate Memory or Accumulator Left                     |n,z,c          |
| ROR     |      |Rotate Memory or Accumulator Right                    |n,z,c          |
| RTI     |      |Return from Interrupt                                 |all except b           |
| RTL     |      |Return from Subroutine Long                           |none           |
| RTS     |      |Return from Subroutine                                |none           |
| SBC     |      |Subtract with Borrow from Accumulator                 |n,v,z,c                |
| SEC     |      |Set Carry Flag                                        |c              |
| SED     |      |Set Decimal Flag                                      |d              |
| SEI     |      |Set Interrupt Disable Flag                            |i              |
| SEP     |      |Set Processor Status Bits                             |all except b per operand               |
| STA     |      |Store Accumulator to Memory                           |none           |
| STP     |      |Stop Processor                                        |none           |
| STX     |      |Store Index Register X to Memory                      |none           |
| STY     |      |Store Index Register Y to Memory                      |none           |
| STZ     |      |Store Zero to Memory                                  |none           |
| TAX     |      |Transfer Accumulator to Index Register X              |n,z            |
| TAY     |      |Transfer Accumulator to Index Register Y              |n,z            |
| TCD     |      |Transfer 16-bit Accumulator to Direct Page Register   |n,z            |
| TCS     |      |Transfer 16-bit Accumulator to Stack Pointer          |none           |
| TDC     |      |Transfer Direct Page Register to 16-bit Accumulator   |n,z            |
| TRB     |      |Test and Reset Memory Bits Against Accumulator        |z              |
| TSB     |      |Test and Set Memory Bits Against Accumulator          |z              |
| TSC     |      |Transfer Stack Pointer to 16-bit Accumulator          |n,z            |
| TSX     |      |Transfer Stack Pointer to Index Register X            |n,z            |
| TXA     |      |Transfer Index Register X to Accumulator              |n,z            |
| TXS     |      |Transfer Index Register X to Stack Pointer            |none           |
| TXY     |      |Transfer Index Register X to Index Register Y         |n,z            |
| TYA     |      |Transfer Index Register Y to Accumulator              |n,z            |
| TYX     |      |Transfer Index Register Y to Index Register X         |n,z            |
| WAI     |      |Wait for Interrupt                                    |none           |
| WDM     |      |Reserved for Future Expansion                         |none (subject to change)               |
| XBA     |      |Exchange B and A 8-bit Accumulators                   |n,z            |
| XCE     |      |Exchange Carry and Emulation Flags                    |m,b/x,c,e      |

# Sort by Addressing modes

Assembler Example	HEX	Addressing Mode 02	C02	816	Bytes
|		Immediate				|6502	|	2	3
|		Implied					|6502	|	1	2
|		Stack (Pull)				|6502	|	1	4
|		Stack (Pull)				|6502	|	1	5
|		Stack (Pull)				|65C02	|	1	410
|		Stack (Pull)				|65816	|	1	4
|		Stack (Pull)				|65816	|	1	41
|		Stack (Push)				|6502	|	1	3
|		Stack (Push)				|6502	|	1	4
|		Stack (Push)				|65C02	|	1	310
|		Stack (Push)				|65816	|	1	3
|		Stack (Push)				|65816	|	1	31
|		Stack (RTI)				|65816	|	1	69
|		Stack (RTL)				|6502	|	1	6
|		Stack (RTS)				|65816	|	1	6
|		Stack/Interrupt				|65816	|	2 18	79
| #const	Immediate				|6502	|	2	3
| #const	Immediate				|6502	|	217	21
| #const	Immediate				|6502	|	2 19	210
| #const	Immediate				|6502	|	217	21
| #const	Immediate				|6502	|	217	21,4
| #const	Immediate				|6502	|	219	210
| (addr)	Absolute Indirect			|6502	|	3	511,12
| (addr,X)	Absolute Indexed Indirect		|6502	|	3	8
| (addr,X)	Absolute Indexed Indirect		|6502	|	3	6
| (dp)		DP Indirect				|6502	|	2	51,2
| (dp)		DP Indirect				|6502	|	2	51,2,4
| (dp)		Stack (DP Indirect)			|6502	|	2	62
| (dp),Y	DP Indirect Indexed, Y			|6502	|	2	51,2,3
| (dp),Y	DP Indirect Indexed, Y			|6502	|	2	51,2,3,4
| (dp),Y	DP Indirect Indexed, Y			|6502	|	2	61,2
| (dp,X)	DP Indexed Indirect,			|6502	|			|6502	|	2	61,2
| (dp,X)	DP Indexed Indirect,			|6502	|			|6502	|	2	61,2,4
| (sr,S),Y	SR Indirect Indexed,Y			|6502	|	2	71
| (sr,S),Y	SR Indirect Indexed,Y			|6502	|	2	71,4
| [addr]	Absolute Indirect Long			|6502	|	3	6
| [dp]		DP Indirect Long			|6502	|	2	61,2
| [dp]		DP Indirect Long			|6502	|	2	61,2,4
| [dp],Y	DP Indirect Long Indexed, Y		|6502	|	2	61,2
| [dp],Y	DP Indirect Long Indexed, Y		|6502	|	2	61,2,4
| A		Accumulator				|6502	|	1	2
| A		Accumulator				|6502	|	1	2
| addr		Absolute				|6502	|	3	41
| addr		Absolute				|6502	|	3	63
| addr		Absolute				|6502	|	3	65
| addr		Absolute				|6502	|	3	3
| addr		Absolute				|6502	|	3	41
| addr		Absolute				|6502	|	3	41,4
| addr		Absolute				|6502	|	3	410
| addr		Absolute				|6502	|	3	6
| addr		Absolute				|6502	|	3	65
| addr		Stack (Absolute)			|6502	|	3	5
| addr,X	Absolute Indexed,			|6502	|			|6502	|	3	41,3
| addr,X	Absolute Indexed,			|6502	|			|6502	|	3	41,3,4
| addr,X	Absolute Indexed,			|6502	|			|6502	|	3	43,10
| addr,X	Absolute Indexed,			|6502	|			|6502	|	3	51
| addr,X	Absolute Indexed,			|6502	|			|6502	|	3	75,6
| addr,X	Absolute Indexed,X			|6502	|	3	41,3
| addr,X	Absolute Indexed,X			|6502	|	3	51
| addr,Y	Absolute Indexed,Y			|6502	|	3	41,3
| addr,Y	Absolute Indexed,Y			|6502	|	3	41,3,4
| addr,Y	Absolute Indexed,Y			|6502	|	3	43,10
| addr,Y	Absolute Indexed,Y			|6502	|	3	51
| const		Stack/Interrupt				|6502	|	218	79
| dp		Direct Page				|6502	|	2	31,2
| dp		Direct Page				|6502	|	2	52,5
| dp		Direct Page				|6502	|	2	31,2
| dp		Direct Page				|6502	|	2	31,2,4
| dp		Direct Page				|6502	|	2	32,10
| dp		Direct Page				|6502	|	2	52,5
| dp,X		DP Indexed,				|6502	|			|6502	|	2	41,2
| dp,X		DP Indexed,				|6502	|			|6502	|	2	41,2,4
| dp,X		DP Indexed,				|6502	|			|6502	|	2	42,10
| dp,X		DP Indexed,				|6502	|			|6502	|	2	62,5
| dp,X		DP Indexed,X				|6502	|	2	41,2
| dp,Y		DP Indexed,Y				|6502	|	2	42,10
| dp,X		DP Indexed,				|6502	|			|6502	|	2	41,2
| label		Program Counter Relative Long		|6502	|	3	4
| label		Stack (PC Relative Long)					|6502	|	3	6
| long		Absolute Long					|6502	|	4	4
| long		Absolute Long					|6502	|	4	51
| long		Absolute Long					|6502	|	4	51,4
| long		Absolute Long					|6502	|	4	8
| long,X	Absolute Long Indexed,X					|6502	|	4	51
| long,X	Absolute Long Indexed,X					|6502	|	4	51,4
| nearlabel	Program Counter Relative				|6502	|	2	27,8
| nearlabel	Program Counter Relative				|6502	|	2	38
| sr,S		Stack Relative					|6502	|	2	41
| sr,S		Stack Relative					|6502	|	2	41,4
| srcbk,destbk	Block Move					|6502	|	3	13

# Unformated 

Assembler Example       HEX     Addressing Mode                 02      C02     816     Bytes   Cycles
ADC (dp,X)              61      DP Indexed Indirect,X           x       x       x       2       61,2,4
ADC sr,S                63      Stack Relative                                  x       2       41,4
ADC dp                  65      Direct Page                     x       x       x       2       31,2,4
ADC [dp]                67      DP Indirect Long                        x       2       61,2,4
ADC #const              69      Immediate               x       x       x       217     21,4
ADC addr                6D      Absolute                x       x       x       3       41,4
ADC long                6F      Absolute Long                   x       4       51,4
ADC ( dp),Y             71      DP Indirect Indexed, Y  x       x       x       2       51,2,3,4
ADC (dp)                72      DP Indirect             x       x       2       51,2,4
ADC (sr,S),Y            73      SR Indirect Indexed,Y                   x       2       71,4
ADC dp,X                75      DP Indexed,X                    x       x       x       2       41,2,4
ADC [dp],Y              77      DP Indirect Long Indexed, Y                     x       2       61,2,4
ADC addr,Y              79      Absolute Indexed,Y      x       x       x       3       41,3,4
ADC addr,X              7D      Absolute Indexed,X      x       x       x       3       41,3,4
ADC long,X              7F      Absolute Long Indexed,X                 x       4       51,4
AND (dp,X)              21      DP Indexed Indirect,X   x       x       x       2       61,2
AND sr,S                23      Stack Relative                  x       2       41
AND dp                  25      Direct Page     x       x       x       2       31,2
AND [dp]                27      DP Indirect Long                        x       2       61,2
AND #const              29      Immediate       x       x       x       217     21
AND addr                2D      Absolute        x       x       x       3       41
AND long                2F      Absolute Long                   x       4       51
AND (dp),Y              31      DP Indirect Indexed, Y  x       x       x       2       51,2,3
AND (dp)                32      DP Indirect             x       x       2       51,2
AND (sr,S),Y            33      SR Indirect Indexed,Y                   x       2       71
AND dp,X                35      DP Indexed,X    x       x       x       2       41,2
AND [dp],Y              37      DP Indirect Long Indexed, Y                     x       2       61,2
AND addr,Y              39      Absolute Indexed,Y      x       x       x       3       41,3
AND addr,X              3D      Absolute Indexed,X      x       x       x       3       41,3
AND long,X              3F      Absolute Long Indexed,X                 x       4       51
ASL dp                  06      Direct Page     x       x       x       2       52,5
ASL A                   0A      Accumulator     x       x       x       1       2
ASL addr                0E      Absolute        x       x       x       3       65
ASL dp,X                16      DP Indexed,X    x       x       x       2       62,5
ASL addr,X              1E      Absolute Indexed,X      x       x       x       3       75,6
BCC nearlabel           90      Program Counter Relative        x       x       x       2       27,8
BCS nearlabel           B0      Program Counter Relative        x       x       x       2       27,8
BEQ nearlabel           F0      Program Counter Relative        x       x       x       2       27,8
BIT dp                  24      Direct Page     x       x       x       2       31,2
BIT addr                2C      Absolute        x       x       x       3       41
BIT dp,X                34      DP Indexed,X            x       x       2       41,2
BIT addr,X              3C      Absolute Indexed,X              x       x       3       41,3
BIT #const              89      Immediate               x       x       217     21
BMI nearlabel           30      Program Counter Relative        x       x       x       2       27,8
BNE nearlabel           D0      Program Counter Relative        x       x       x       2       27,8
BPL nearlabel           10      Program Counter Relative        x       x       x       2       27,8
BRA nearlabel           80      Program Counter Relative                x       x       2       38
BRK                     00      Stack/Interrupt x       x       x       2 18    79
BRL label               82      Program Counter Relative Long                   x       3       4
BVC nearlabel           50      Program Counter Relative        x       x       x       2       27,8
BVS nearlabel           70      Program Counter Relative        x       x       x       2       27,8
CLC                     18      Implied x       x       x       1       2
CLD                     D8      Implied x       x       x       1       2
CLI                     58      Implied x       x       x       1       2
CLV                     B8      Implied x       x       x       1       2
CMP (dp,X)              C1      DP Indexed Indirect,X   x       x       x       2       61,2
CMP sr,S                C3      Stack Relative                  x       2       41
CMP dp                  C5      Direct Page     x       x       x       2       31,2
CMP [dp]                C7      DP Indirect Long                        x       2       61,2
CMP #const              C9      Immediate       x       x       x       217     21
CMP addr                CD      Absolute        x       x       x       3       41
CMP long                CF      Absolute Long                   x       4       51
CMP (dp),Y              D1      DP Indirect Indexed, Y  x       x       x       2       51,2,3
CMP (dp)                D2      DP Indirect             x       x       2       51,2
CMP (sr,S),Y            D3      SR Indirect Indexed,Y                   x       2       71
CMP dp,X                D5      DP Indexed,X    x       x       x       2       41,2
CMP [dp],Y              D7      DP Indirect Long Indexed, Y                     x       2       61,2
CMP addr,Y              D9      Absolute Indexed,Y      x       x       x       3       41,3
CMP addr,X              DD      Absolute Indexed,X      x       x       x       3       41,3
CMP long,X              DF      Absolute Long Indexed,X                 x       4       51
COP const               02      Stack/Interrupt                 x       218     79
CPX #const              E0      Immediate       x       x       x       219     210
CPX dp                  E4      Direct Page     x       x       x       2       32,10
CPX addr                EC      Absolute        x       x       x       3       410
CPY #const              C0      Immediate       x       x       x       219     210
CPY dp                  C4      Direct Page     x       x       x       2       32,10
CPY addr                CC      Absolute        x       x       x       3       410
DEC A                   3A      Accumulator             x       x       1       2
DEC dp                  C6      Direct Page     x       x       x       2       52,5
DEC addr                CE      Absolute        x       x       x       3       65
DEC dp,X                D6      DP Indexed,X    x       x       x       2       62,5
DEC addr,X              DE      Absolute Indexed,X      x       x       x       3       75,6
DEX                     CA      Implied x       x       x       1       2
DEY                     88      Implied x       x       x       1       2
EOR (dp,X)              41      DP Indexed Indirect,X   x       x       x       2       61,2
EOR sr,S                43      Stack Relative                  x       2       41
EOR dp                  45      Direct Page     x       x       x       2       31,2
EOR [dp]                47      DP Indirect Long                        x       2       61,2
EOR #const              49      Immediate       x       x       x       217     21
EOR addr                4D      Absolute        x       x       x       3       41
EOR long                4F      Absolute Long                   x       4       51
EOR (dp),Y              51      DP Indirect Indexed, Y  x       x       x       2       51,2,3
EOR (dp)                52      DP Indirect             x       x       2       51,2
EOR (sr,S),Y            53      SR Indirect Indexed,Y                   x       2       71
EOR dp,X                55      DP Indexed,X    x       x       x       2       41,2
EOR [dp],Y              57      DP Indirect Long Indexed, Y                     x       2       61,2
EOR addr,Y              59      Absolute Indexed,Y      x       x       x       3       41,3
EOR addr,X              5D      Absolute Indexed,X      x       x       x       3       41,3
EOR long,X              5F      Absolute Long Indexed,X                 x       4       51
INC A                   1A      Accumulator             x       x       1       2
INC dp                  E6      Direct Page     x       x       x       2       52,5
INC addr                EE      Absolute        x       x       x       3       65
INC dp,X                F6      DP Indexed,X    x       x       x       2       62,5
INC addr,X              FE      Absolute Indexed,X      x       x       x       3       75,6
INX                     E8      Implied x       x       x       1       2
INY                     C8      Implied x       x       x       1       2
JMP addr                4C      Absolute        x       x       x       3       3
JMP long                5C      Absolute Long                   x       4       4
JMP (addr)              6C      Absolute Indirect       x       x       x       3       511,12
JMP (addr,X)            7C      Absolute Indexed Indirect               x       x       3       6
JMP [addr]              DC      Absolute Indirect Long                  x       3       6
JSR addr                20      Absolute        x       x       x       3       6
JSR long                22      Absolute Long                   x       4       8
JSR (addr,X)            FC      Absolute Indexed Indirect                       x       3       8
LDA (dp,X)              A1      DP Indexed Indirect,X   x       x       x       2       61,2
LDA sr,S                A3      Stack Relative                  x       2       41
LDA dp                  A5      Direct Page     x       x       x       2       31,2
LDA [dp]                A7      DP Indirect Long                        x       2       61,2
LDA #const              A9      Immediate       x       x       x       217     21
LDA addr                AD      Absolute        x       x       x       3       41
LDA long                AF      Absolute Long                   x       4       51
LDA (dp),Y              B1      DP Indirect Indexed, Y  x       x       x       2       51,2,3
LDA (dp)                B2      DP Indirect             x       x       2       51,2
LDA (sr,S),Y            B3      SR Indirect Indexed,Y                   x       2       71
LDA dp,X                B5      DP Indexed,X    x       x       x       2       41,2
LDA [dp],Y              B7      DP Indirect Long Indexed, Y                     x       2       61,2
LDA addr,Y              B9      Absolute Indexed,Y      x       x       x       3       41,3
LDA addr,X              BD      Absolute Indexed,X      x       x       x       3       41,3
LDA long,X              BF      Absolute Long Indexed,X                 x       4       51
LDX #const              A2      Immediate       x       x       x       2 19    210
LDX dp                  A6      Direct Page     x       x       x       2       32,10
LDX addr                AE      Absolute        x       x       x       3       410
LDX dp,Y                B6      DP Indexed,Y    x       x       x       2       42,10
LDX addr,Y              BE      Absolute Indexed,Y      x       x       x       3       43,10
LDY #const              A0      Immediate       x       x       x       2 19    210
LDY dp                  A4      Direct Page     x       x       x       2       32,10
LDY addr                AC      Absolute        x       x       x       3       410
LDY dp,X                B4      DP Indexed,X    x       x       x       2       42,10
LDY addr,X              BC      Absolute Indexed,X      x       x       x       3       43,10
LSR dp                  46      Direct Page     x       x       x       2       52,5
LSR A                   4A      Accumulator     x       x       x       1       2
LSR addr                4E      Absolute        x       x       x       3       65
LSR dp,X                56      DP Indexed,X    x       x       x       2       62,5
LSR addr,X              5E      Absolute Indexed,X      x       x       x       3       75,6
MVN srcbk,destbk        54      Block Move                      x       3       13
MVN srcbk,destbk        44      Block Move                      x       3       13
NOP                     EA      Implied x       x       x       1       2
ORA (dp,X)              01      DP Indexed Indirect,X   x       x       x       2       61,2
ORA sr,S                03      Stack Relative                  x       2       41
ORA dp                  05      Direct Page     x       x       x       2       31,2
ORA [dp]                07      DP Indirect Long                        x       2       61,2
ORA #const              09      Immediate       x       x       x       217     21
ORA addr                0D      Absolute        x       x       x       3       41
ORA long                0F      Absolute Long                   x       4       51
ORA (dp),Y              11      DP Indirect Indexed, Y  x       x       x       2       51,2,3
ORA (dp)                12      DP Indirect             x       x       2       51,2
ORA (sr,S),Y            13      SR Indirect Indexed,Y                   x       2       71
ORA dp,X                15      DP Indexed,X    x       x       x       2       41,2
ORA [dp],Y              17      DP Indirect Long Indexed, Y                     x       2       61,2
ORA addr,Y              19      Absolute Indexed,Y      x       x       x       3       41,3
ORA addr,X              1D      Absolute Indexed,X      x       x       x       3       41,3
ORA long,X              1F      Absolute Long Indexed,X                 x       4       51
PEA addr                F4      Stack (Absolute)                        x       3       5
PEI (dp)                D4      Stack (DP Indirect)                     x       2       62
PER label               62      Stack (PC Relative Long)                        x       3       6
PHA                     48      Stack (Push)    x       x       x       1       31
PHB                     8B      Stack (Push)                    x       1       3
PHD                     0B      Stack (Push)                    x       1       4
PHK                     4B      Stack (Push)                    x       1       3
PHP                     08      Stack (Push)    x       x       x       1       3
PHX                     DA      Stack (Push)            x       x       1       310
PHY                     5A      Stack (Push)            x       x       1       310
PLA                     68      Stack (Pull)    x       x       x       1       41
PLB                     AB      Stack (Pull)                    x       1       4
PLD                     2B      Stack (Pull)                    x       1       5
PLP                     28      Stack (Pull)    x       x       x       1       4
PLX                     FA      Stack (Pull)            x       x       1       410
PLY                     7A      Stack (Pull)            x       x       1       410
REP #const              C2      Immediate                       x       2       3
ROL dp                  26      Direct Page     x       x       x       2       52,5
ROL A                   2A      Accumulator     x       x       x       1       2
ROL addr                2E      Absolute        x       x       x       3       65
ROL dp,X                36      DP Indexed,X    x       x       x       2       62,5
ROL addr,X              3E      Absolute Indexed,X      x       x       x       3       75,6
ROR dp                  66      Direct Page     x       x       x       2       52,5
ROR A                   6A      Accumulator     x       x       x       1       2
ROR addr                6E      Absolute        x       x       x       3       65
ROR dp,X                76      DP Indexed,X    x       x       x       2       62,5
ROR addr,X              7E      Absolute Indexed,X      x       x       x       3       75,6
RTI                     40      Stack (RTI)     x       x       x       1       69
RTL                     6B      Stack (RTL)                     x       1       6
RTS                     60      Stack (RTS)     x       x       x       1       6
SBC (dp,X)              E1      DP Indexed Indirect,X   x       x       x       2       61,2,4
SBC sr,S                E3      Stack Relative                  x       2       41,4
SBC dp                  E5      Direct Page     x       x       x       2       31,2,4
SBC [dp]                E7      DP Indirect Long                        x       2       61,2,4
SBC #const              E9      Immediate       x       x       x       217     21,4
SBC addr                ED      Absolute        x       x       x       3       41,4
SBC long                EF      Absolute Long                   x       4       51,4
SBC (dp),Y              F1      DP Indirect Indexed, Y  x       x       x       2       51,2,3,4
SBC (dp)                F2      DP Indirect             x       x       2       51,2,4
SBC (sr,S),Y            F3      SR Indirect Indexed,Y                   x       2       71,4
SBC dp,X                F5      DP Indexed,X    x       x       x       2       41,2,4
SBC [dp],Y              F7      DP Indirect Long Indexed, Y                     x       2       61,2,4
SBC addr,Y              F9      Absolute Indexed,Y      x       x       x       3       41,3,4
SBC addr,X              FD      Absolute Indexed,X      x       x       x       3       41,3,4
SBC long,X              FF      Absolute Long Indexed,X                 x       4       51,4
SEC                     38      Implied x       x       x       1       2
SED                     F8      Implied x       x       x       1       2
SEI                     78      Implied x       x       x       1       2
SEP                     E2      Immediate                       x       2       3
STA (dp,X)              81      DP Indexed Indirect,X   x       x       x       2       61,2
STA sr,S                83      Stack Relative                  x       2       41
STA dp                  85      Direct Page     x       x       x       2       31,2
STA [dp]                87      DP Indirect Long                        x       2       61,2
STA addr                8D      Absolute        x       x       x       3       41
STA long                8F      Absolute Long                   x       4       51
STA (dp),Y              91      DP Indirect Indexed, Y  x       x       x       2       61,2
STA (dp)                92      DP Indirect             x       x       2       51,2
STA (sr,S),Y            93      SR Indirect Indexed,Y                   x       2       71
STA dpX                 95      DP Indexed,X    x       x       x       2       41,2
STA [dp],Y              97      DP Indirect Long Indexed, Y                     x       2       61,2
STA addr,Y              99      Absolute Indexed,Y      x       x       x       3       51
STA addr,X              9D      Absolute Indexed,X      x       x       x       3       51
STA long,X              9F      Absolute Long Indexed,X                 x       4       51
STP                     DB      Implied                 x       1       314
STX dp                  86      Direct Page     x       x       x       2       32,10
STX addr                8E      Absolute        x       x       x       3       410
STX dp,Y                96      DP Indexed,Y    x       x       x       2       42,10
STY dp                  84      Direct Page     x       x       x       2       32,10
STY addr                8C      Absolute        x       x       x       3       410
STY dp,X                94      DP Indexed,X    x       x       x       2       42,10
STZ dp                  64      Direct Page             x       x       2       31,2
STZ dp,X                74      DP Indexed,X            x       x       2       41,2
STZ addr                9C      Absolute                x       x       3       41
STZ addr,X              9E      Absolute Indexed,X              x       x       3       51
TAX                     AA      Implied x       x       x       1       2
TAY                     A8      Implied x       x       x       1       2
TCD                     5B      Implied                 x       1       2
TCS                     1B      Implied                 x       1       2
TDC                     7B      Implied                 x       1       2
TRB dp                  14      Direct Page             x       x       2       52,5
TRB addr                1C      Absolute                x       x       3       63
TSB dp                  04      Direct Page             x       x       2       52,5
TSB addr                0C      Absolute                x       x       3       65
TSC                     3B      Implied                 x       1       2
TSX                     BA      Implied x       x       x       1       2
TXA                     8A      Implied x       x       x       1       2
TXS                     9A      Implied x       x       x       1       2
TXY                     9B      Implied                 x       1       2
TYA                     98      Implied x       x       x       1       2
TYX                     BB      Implied                 x       1       2
WAI                     CB      Implied                 x       1       315
WDM                     42      n/a                     x       2 16    n/a16
XBA                     EB      Implied                 x       1       3
XCE                     FB      Implied                 x       1       2
