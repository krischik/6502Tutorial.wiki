
## CPU variants

It should be noted that not all instruction are available on all CPUs.

|	 | Available on				|
|--------|--------------------------------------|
| 6502	 | 6502					|
| 60C02  | 6502, 60C02				|
| R	 | R-60C02 and newer WDC-60C02		|
| WDC	 | only WDC-60C02 and WDC-65816		|
| 65816  | 6502, 60C02, 65816			|

| HEX	| Assembler Example	|Addressing Mode		|CPU   | Bytes   |
|-------|-----------------------|-------------------------------|-----:|--------:|
| 00	| BRK			|Stack/Interrupt		| 6502 |	2|
| 01	| ORA (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| 02	| COP const		|Stack/Interrupt		|65816 |	2|
| 03	| ORA sr,S		|Stack Relative			|65816 |	2|
| 04	| TSB dp		|Direct Page			|65C02 |	2|
| 05	| ORA dp		|Direct Page			| 6502 |	2|
| 06	| ASL dp		|Direct Page			| 6502 |	2|
| 07	| ORA [dp]		|DP Indirect Long		|65816 |	2|
| 08	| PHP			|Stack (Push)			| 6502 |	1|
| 09	| ORA #const		|Immediate			| 6502 |	2|
| 0A	| ASL A			|Accumulator			| 6502 |	1|
| 0B	| PHD			|Stack (Push)			|65816 |	1|
| 0C	| TSB addr		|Absolute			|65C02 |	3|
| 0D	| ORA addr		|Absolute			| 6502 |	3|
| 0E	| ASL addr		|Absolute			| 6502 |	3|
| 0F	| ORA long		|Absolute Long			|65816 |	4|
| 10	| BPL nearlabel		|Program Counter Relative	| 6502 |	2|
| 11	| ORA (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| 12	| ORA (dp)		|DP Indirect			|65C02 |	2|
| 13	| ORA (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| 14	| TRB dp		|Direct Page			|65C02 |	2|
| 15	| ORA dp,X		|DP Indexed,X			| 6502 |	2|
| 16	| ASL dp,X		|DP Indexed,X			| 6502 |	2|
| 17	| ORA [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| 18	| CLC			|Implied			| 6502 |	1|
| 19	| ORA addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| 1A	| INA			|Accumulator			|65C02 |	1|
| 1B	| TCS			|Implied			|65816 |	1|
| 1C	| TRB addr		|Absolute			|65C02 |	3|
| 1D	| ORA addr,X		|Absolute Indexed,X		| 6502 |	3|
| 1E	| ASL addr,X		|Absolute Indexed,X		| 6502 |	3|
| 1F	| ORA long,X		|Absolute Long Indexed,X	|65816 |	4|
| 20	| JSR addr		|Absolute			| 6502 |	3|
| 21	| AND (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| 22	| JSR long		|Absolute Long			|65816 |	4|
| 23	| AND sr,S		|Stack Relative			|65816 |	2|
| 24	| BIT dp		|Direct Page			| 6502 |	2|
| 25	| AND dp		|Direct Page			| 6502 |	2|
| 26	| ROL dp		|Direct Page			| 6502 |	2|
| 27	| AND [dp]		|DP Indirect Long		|65816 |	2|
| 28	| PLP			|Stack (Pull)			| 6502 |	1|
| 29	| AND #const		|Immediate			| 6502 |	2|
| 2A	| ROL A			|Accumulator			| 6502 |	1|
| 2B	| PLD			|Stack (Pull)			|65816 |	1|
| 2C	| BIT addr		|Absolute			| 6502 |	3|
| 2D	| AND addr		|Absolute			| 6502 |	3|
| 2E	| ROL addr		|Absolute			| 6502 |	3|
| 2F	| AND long		|Absolute Long			|65816 |	4|
| 30	| BMI nearlabel		|Program Counter Relative	| 6502 |	2|
| 31	| AND (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| 32	| AND (dp)		|DP Indirect			|65C02 |	2|
| 33	| AND (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| 34	| BIT dp,X		|DP Indexed,X			|65C02 |	2|
| 35	| AND dp,X		|DP Indexed,X			| 6502 |	2|
| 36	| ROL dp,X		|DP Indexed,X			| 6502 |	2|
| 37	| AND [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| 38	| SEC			|Implied			| 6502 |	1|
| 39	| AND addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| 3A	| DEA			|Accumulator			|65C02 |	1|
| 3B	| TSC			|Implied			|65816 |	1|
| 3C	| BIT addr,X		|Absolute Indexed,X		|65C02 |	3|
| 3D	| AND addr,X		|Absolute Indexed,X		| 6502 |	3|
| 3E	| ROL addr,X		|Absolute Indexed,X		| 6502 |	3|
| 3F	| AND long,X		|Absolute Long Indexed,X	|65816 |	4|
| 40	| RTI			|Stack (RTI)			| 6502 |	1|
| 41	| EOR (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| 42	| WDM			|Implied			|65816 |	2|
| 43	| EOR sr,S		|Stack Relative			|65816 |	2|
| 44	| MVN srcbk,destbk	|Block Move			|65816 |	3|
| 45	| EOR dp		|Direct Page			| 6502 |	2|
| 46	| LSR dp		|Direct Page			| 6502 |	2|
| 47	| EOR [dp]		|DP Indirect Long		|65816 |	2|
| 48	| PHA			|Stack (Push)			| 6502 |	1|
| 49	| EOR #const		|Immediate			| 6502 |	2|
| 4A	| LSR A			|Accumulator			| 6502 |	1|
| 4B	| PHK			|Stack (Push)			|65816 |	1|
| 4C	| JMP addr		|Absolute			| 6502 |	3|
| 4D	| EOR addr		|Absolute			| 6502 |	3|
| 4E	| LSR addr		|Absolute			| 6502 |	3|
| 4F	| EOR long		|Absolute Long			|65816 |	4|
| 50	| BVC nearlabel		|Program Counter Relative	| 6502 |	2|
| 51	| EOR (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| 52	| EOR (dp)		|DP Indirect			|65C02 |	2|
| 53	| EOR (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| 54	| MVN srcbk,destbk	|Block Move			|65816 |	3|
| 55	| EOR dp,X		|DP Indexed,X			| 6502 |	2|
| 56	| LSR dp,X		|DP Indexed,X			| 6502 |	2|
| 57	| EOR [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| 58	| CLI			|Implied			| 6502 |	1|
| 59	| EOR addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| 5A	| PHY			|Stack (Push)			|65C02 |	1|
| 5B	| TCD			|Implied			|65816 |	1|
| 5C	| JMP long		|Absolute Long			|65816 |	4|
| 5D	| EOR addr,X		|Absolute Indexed,X		| 6502 |	3|
| 5E	| LSR addr,X		|Absolute Indexed,X		| 6502 |	3|
| 5F	| EOR long,X		|Absolute Long Indexed,X	|65816 |	4|
| 60	| RTS			|Stack (RTS)			| 6502 |	1|
| 61	| ADC (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| 62	| PER label		|Stack (PC Relative Long)	|65816 |	3|
| 63	| ADC sr,S		|Stack Relative			|65816 |	2|
| 64	| STZ dp		|Direct Page			|65C02 |	2|
| 65	| ADC dp		|Direct Page			| 6502 |	2|
| 66	| ROR dp		|Direct Page			| 6502 |	2|
| 67	| ADC [dp]		|DP Indirect Long		|65816 |	2|
| 68	| PLA			|Stack (Pull)			| 6502 |	1|
| 69	| ADC #const		|Immediate			| 6502 |	2|
| 6A	| ROR A			|Accumulator			| 6502 |	1|
| 6B	| RTL			|Stack (RTL)			|65816 |	1|
| 6C	| JMP (addr)		|Absolute Indirect		| 6502 |	3|
| 6D	| ADC addr		|Absolute			| 6502 |	3|
| 6E	| ROR addr		|Absolute			| 6502 |	3|
| 6F	| ADC long		|Absolute Long			|65816 |	4|
| 70	| BVS nearlabel		|Program Counter Relative	| 6502 |	2|
| 71	| ADC (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| 72	| ADC (dp)		|DP Indirect			|65C02 |	2|
| 73	| ADC (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| 74	| STZ dp,X		|DP Indexed,X			|65C02 |	2|
| 75	| ADC dp,X		|DP Indexed,X			| 6502 |	2|
| 76	| ROR dp,X		|DP Indexed,X			| 6502 |	2|
| 77	| ADC [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| 78	| SEI			|Implied			| 6502 |	1|
| 79	| ADC addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| 7A	| PLY			|Stack (Pull)			|65C02 |	1|
| 7B	| TDC			|Implied			|65816 |	1|
| 7C	| JMP (addr,X)		|Absolute Indexed Indirect	|65C02 |	3|
| 7D	| ADC addr,X		|Absolute Indexed,X		| 6502 |	3|
| 7E	| ROR addr,X		|Absolute Indexed,X		| 6502 |	3|
| 7F	| ADC long,X		|Absolute Long Indexed,X	|65816 |	4|
| 80	| BRA nearlabel		|Program Counter Relative	|65C02 |	2|
| 81	| STA (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| 82	| BRL label		|Program Counter Relative Long	|65816 |	3|
| 83	| STA sr,S		|Stack Relative			|65816 |	2|
| 84	| STY dp		|Direct Page			| 6502 |	2|
| 85	| STA dp		|Direct Page			| 6502 |	2|
| 86	| STX dp		|Direct Page			| 6502 |	2|
| 87	| STA [dp]		|DP Indirect Long		|65816 |	2|
| 88	| DEY			|Implied			| 6502 |	1|
| 89	| BIT #const		|Immediate			|65C02 |	2|
| 8A	| TXA			|Implied			| 6502 |	1|
| 8B	| PHB			|Stack (Push)			|65816 |	1|
| 8C	| STY addr		|Absolute			| 6502 |	3|
| 8D	| STA addr		|Absolute			| 6502 |	3|
| 8E	| STX addr		|Absolute			| 6502 |	3|
| 8F	| STA long		|Absolute Long			|65816 |	4|
| 90	| BCC nearlabel		|Program Counter Relative	| 6502 |	2|
| 91	| STA (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| 92	| STA (dp)		|DP Indirect			|65C02 |	2|
| 93	| STA (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| 94	| STY dp,X		|DP Indexed,X			| 6502 |	2|
| 95	| STA dpX		|DP Indexed,X			| 6502 |	2|
| 96	| STX dp,Y		|DP Indexed,Y			| 6502 |	2|
| 97	| STA [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| 98	| TYA			|Implied			| 6502 |	1|
| 99	| STA addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| 9A	| TXS			|Implied			| 6502 |	1|
| 9B	| TXY			|Implied			|65816 |	1|
| 9C	| STZ addr		|Absolute			|65C02 |	3|
| 9D	| STA addr,X		|Absolute Indexed,X		| 6502 |	3|
| 9E	| STZ addr,X		|Absolute Indexed,X		|65C02 |	3|
| 9F	| STA long,X		|Absolute Long Indexed,X	|65816 |	4|
| A0	| LDY #const		|Immediate			| 6502 |	2|
| A1	| LDA (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| A2	| LDX #const		|Immediate			| 6502 |	2|
| A3	| LDA sr,S		|Stack Relative			|65816 |	2|
| A4	| LDY dp		|Direct Page			| 6502 |	2|
| A5	| LDA dp		|Direct Page			| 6502 |	2|
| A6	| LDX dp		|Direct Page			| 6502 |	2|
| A7	| LDA [dp]		|DP Indirect Long		|65816 |	2|
| A8	| TAY			|Implied			| 6502 |	1|
| A9	| LDA #const		|Immediate			| 6502 |	2|
| AA	| TAX			|Implied			| 6502 |	1|
| AB	| PLB			|Stack (Pull)			|65816 |	1|
| AC	| LDY addr		|Absolute			| 6502 |	3|
| AD	| LDA addr		|Absolute			| 6502 |	3|
| AE	| LDX addr		|Absolute			| 6502 |	3|
| AF	| LDA long		|Absolute Long			|65816 |	4|
| B0	| BCS nearlabel		|Program Counter Relative	| 6502 |	2|
| B1	| LDA (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| B2	| LDA (dp)		|DP Indirect			|65C02 |	2|
| B3	| LDA (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| B4	| LDY dp,X		|DP Indexed,X			| 6502 |	2|
| B5	| LDA dp,X		|DP Indexed,X			| 6502 |	2|
| B6	| LDX dp,Y		|DP Indexed,Y			| 6502 |	2|
| B7	| LDA [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| B8	| CLV			|Implied			| 6502 |	1|
| B9	| LDA addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| BA	| TSX			|Implied			| 6502 |	1|
| BB	| TYX			|Implied			|65816 |	1|
| BC	| LDY addr,X		|Absolute Indexed,X		| 6502 |	3|
| BD	| LDA addr,X		|Absolute Indexed,X		| 6502 |	3|
| BE	| LDX addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| BF	| LDA long,X		|Absolute Long Indexed,X	|65816 |	4|
| C0	| CPY #const		|Immediate			| 6502 |	2|
| C1	| CMP (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| C2	| REP #const		|Immediate			|65816 |	2|
| C3	| CMP sr,S		|Stack Relative			|65816 |	2|
| C4	| CPY dp		|Direct Page			| 6502 |	2|
| C5	| CMP dp		|Direct Page			| 6502 |	2|
| C6	| DEC dp		|Direct Page			| 6502 |	2|
| C7	| CMP [dp]		|DP Indirect Long		|65816 |	2|
| C8	| INY			|Implied			| 6502 |	1|
| C9	| CMP #const		|Immediate			| 6502 |	2|
| CA	| DEX			|Implied			| 6502 |	1|
| CB	| WAI			|Implied			|65816 |	1|
| CC	| CPY addr		|Absolute			| 6502 |	3|
| CD	| CMP addr		|Absolute			| 6502 |	3|
| CE	| DEC addr		|Absolute			| 6502 |	3|
| CF	| CMP long		|Absolute Long			|65816 |	4|
| D0	| BNE nearlabel		|Program Counter Relative	| 6502 |	2|
| D1	| CMP (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| D2	| CMP (dp)		|DP Indirect			|65C02 |	2|
| D3	| CMP (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| D4	| PEI (dp)		|Stack (DP Indirect)		|65816 |	2|
| D5	| CMP dp,X		|DP Indexed,X			| 6502 |	2|
| D6	| DEC dp,X		|DP Indexed,X			| 6502 |	2|
| D7	| CMP [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| D8	| CLD			|Implied			| 6502 |	1|
| D9	| CMP addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| DA	| PHX			|Stack (Push)			|65C02 |	1|
| DB	| STP			|Implied			|65816 |	1|
| DC	| JMP [addr]		|Absolute Indirect Long		|65816 |	3|
| DD	| CMP addr,X		|Absolute Indexed,X		| 6502 |	3|
| DE	| DEC addr,X		|Absolute Indexed,X		| 6502 |	3|
| DF	| CMP long,X		|Absolute Long Indexed,X	|65816 |	4|
| E0	| CPX #const		|Immediate			| 6502 |	2|
| E1	| SBC (dp,X)		|DP Indexed Indirect,X		| 6502 |	2|
| E2	| SEP #const		|Immediate			|65816 |	2|
| E3	| SBC sr,S		|Stack Relative			|65816 |	2|
| E4	| CPX dp		|Direct Page			| 6502 |	2|
| E5	| SBC dp		|Direct Page			| 6502 |	2|
| E6	| INC dp		|Direct Page			| 6502 |	2|
| E7	| SBC [dp]		|DP Indirect Long		|65816 |	2|
| E8	| INX			|Implied			| 6502 |	1|
| E9	| SBC #const		|Immediate			| 6502 |	2|
| EA	| NOP			|Implied			| 6502 |	1|
| EB	| XBA			|Implied			|65816 |	1|
| EC	| CPX addr		|Absolute			| 6502 |	3|
| ED	| SBC addr		|Absolute			| 6502 |	3|
| EE	| INC addr		|Absolute			| 6502 |	3|
| EF	| SBC long		|Absolute Long			|65816 |	4|
| F0	| BEQ nearlabel		|Program Counter Relative	| 6502 |	2|
| F1	| SBC (dp),Y		|DP Indirect Indexed, Y		| 6502 |	2|
| F2	| SBC (dp)		|DP Indirect			|65C02 |	2|
| F3	| SBC (sr,S),Y		|SR Indirect Indexed,Y		|65816 |	2|
| F4	| PEA addr		|Stack (Absolute)		|65816 |	3|
| F5	| SBC dp,X		|DP Indexed,X			| 6502 |	2|
| F6	| INC dp,X		|DP Indexed,X			| 6502 |	2|
| F7	| SBC [dp],Y		|DP Indirect Long Indexed, Y	|65816 |	2|
| F8	| SED			|Implied			| 6502 |	1|
| F9	| SBC addr,Y		|Absolute Indexed,Y		| 6502 |	3|
| FA	| PLX			|Stack (Pull)			|65C02 |	1|
| FB	| XCE			|Implied			|65816 |	1|
| FC	| JSR (addr,X)		|Absolute Indexed Indirect	|65816 |	3|
| FD	| SBC addr,X		|Absolute Indexed,X		| 6502 |	3|
| FE	| INC addr,X		|Absolute Indexed,X		| 6502 |	3|
| FF	| SBC long,X		|Absolute Long Indexed,X	|65816 |	4|


| 0F    | BBR0 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 1F    | BBR1 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |      
| 2F    | BBR2 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 3F    | BBR3 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 4F    | BBR4 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 5F    | BBR5 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 6F    | BBR6 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 7F    | BBR7 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 8F    | BBS0 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 9F    | BBS1 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| AF    | BBS2 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| BF    | BBS3 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| CF    | BBS4 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| DF    | BBS5 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| EF    | BBS6 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| FF    | BBS7 zp,rel           | bit in zero page and Program Counter Relative | R	 | 3 |     
| 07    | RMB0 zp               | bit in zero page				 | R	 | 2 |     
| 17    | RMB1 zp               | bit in zero page				 | R	 | 2 |     
| 27    | RMB2 zp               | bit in zero page				 | R	 | 2 |     
| 37    | RMB3 zp               | bit in zero page				 | R	 | 2 |     
| 47    | RMB4 zp               | bit in zero page				 | R	 | 2 |     
| 57    | RMB5 zp               | bit in zero page				 | R	 | 2 |     
| 67    | RMB6 zp               | bit in zero page				 | R	 | 2 |     
| 77    | RMB7 zp               | bit in zero page				 | R	 | 2 |     
| 87    | SMB0 zp               | bit in zero page				 | R	 | 2 |     
| 97    | SMB1 zp               | bit in zero page				 | R	 | 2 |     
| A7    | SMB2 zp               | bit in zero page				 | R	 | 2 |     
| B7    | SMB3 zp               | bit in zero page				 | R	 | 2 |     
| C7    | SMB4 zp               | bit in zero page				 | R	 | 2 |     
| D7    | SMB5 zp               | bit in zero page				 | R	 | 2 |     
| E7    | SMB6 zp               | bit in zero page				 | R	 | 2 |     
| F7    | SMB7 zp               | bit in zero page				 | R	 | 2 |     

<!-- vim: set wrap tabstop=8 shiftwidth=8 softtabstop=8 noexpandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
