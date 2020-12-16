# Addressing Modes

| mnemonic	| Alias		| Description					| CPU	| Bytes |
|---------------|---------------|-----------------------------------------------|-------|-------|
|		|		| Implied					| 6502	| 1	|
|		|		| n/a						| 65816 | 2	|
|		|		| Stack (Pull / Push)				| 6502	| 1	|
|		| A		| Accumulator					| 6502	| 1	|
| #const	|		| Immediate					| 6502	| 2	|
| (addr)	|		| Absolute Indirect				| 6502	| 3	|
| (addr,X)	|		| Absolute Indexed Indirect			| 65C02 | 3	|
| (dp)		| (zp)		| DP Indirect					| 65C02 | 2	|
| (dp)		|		| Stack (DP Indirect)				| 65816 | 2	|
| (dp),Y	| (zp),Y	| DP Indirect Indexed,Y				| 6502	| 2	|
| (dp,X)	| (zp,X)	| DP Indexed Indirect,X				| 6502	| 2	|
| (sr,S),Y	|		| Stack Relative Indirect Indexed,Y		| 65816 | 2	|
| [addr]	|		| Absolute Indirect Long			| 65816 | 3	|
| [dp]		|		| DP Indirect Long				| 65816 | 2	|
| [dp],Y	|		| DP Indirect Long Indexed,Y			| 65816 | 2	|
| addr		|		| Absolute					| 6502	| 3	|
| addr		|		| Stack (Absolute)				| 65816 | 3	|
| addr,X	|		| Absolute Indexed,X				| 6502	| 3	|
| addr,Y	|		| Absolute Indexed,Y				| 6502	| 3	|
| bit,zp	| bit	zp	| bit in zero page				| R	| 2	|
| bit,zp,rel	| bit	zp,rel	| bit in zero page and Program Counter Relative	| R	| 3	|
| const		|		| Stack/Interrupt				| 65816 | 2	|
| dp		| zp		| Direct Page					| 6502	| 2	|
| dp,X		| zp,X		| DP Indexed,X					| 6502	| 2	|
| dp,Y		| zp,Y		| DP Indexed,Y					| 6502	| 2	|
| long		|		| Absolute Long					| 65816 | 4	|
| long		|		| Program Counter Relative Long			| 65816 | 3	|
| long,X	|		| Absolute Long Indexed,X			| 65816 | 4	|
| rel		|		| Program Counter Relative			| 6502	| 2	|
| rellong	|		| Stack (PC Relative Long)			| 65816 | 3	|
| sr,S		|		| Stack Relative				| 65816 | 2	|
| srcbk,destbk	|		| Block Move					| 65816 | 3	|


## CPU variants

It should be noted that not all instruction are available on all CPUs.

|	 | Available on				|
|--------|--------------------------------------|
| 6502	 | 6502					|
| 60C02  | 6502, 60C02				|
| R	 | R-60C02 and newer WDC-60C02		|
| WDC	 | only WDC-60C02 and WDC-65816		|
| 65816  | 6502, 60C02, 65816			|

## Abbreviations

| mnemonic | Alias | Description							|
|----------|-------|--------------------------------------------------------------------|
| (dp)	   | (zp)  | 16 bit indirect address in direct/zero page			|
| [dp]	   |	   | 24 bit indirect address in direct page Only available for 65816	|
| addr	   |	   | 16 absolute address						|
| bit	   |	   | Bit number (0 … 7)							|
| dp	   | zp    | Zero page on 6502 and 65C02. Direct page in 65816			|
| long	   |	   | 24 bit address. Only available for 65816				|
| rel	   |	   | 8 bit relative							|
| rellong  |	   | 16 bit relative							|
| sr	   |	   | Stack relative							|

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

<!-- vim: set wrap tabstop=8 shiftwidth=8 softtabstop=8 noexpandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
