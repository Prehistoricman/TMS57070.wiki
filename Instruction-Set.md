# Instruction Description
## Overview
As is common in DSPs, multiple instructions can be executed in a single cycle. In the case of the TMS57070, there are up to two opcodes per PMEM word, and one PMEM word per cycle. If there is a secondary instruction, it is executed first. In general, the primary instruction performs calculations and the secondary instruction transfers data. Data bus collisions appear to be impossible in this architecture, given that only the secondary instruction may write to memory.

The core first decodes the primary instruction and checks its two highest bits. With these, it determines if the opcode is < 0x80, >= 0x80 and < 0xC0, or >= 0xC0. Those 3 conditions make up the 1, 2, and 3 classes.
Class 1 instructions have 1 primary and 1 secondary opcode. The secondary opcode uses a different instruction set to the primary one. Class 2 instructions have two primary opcodes. Class 3 instructions have a single primary opcode.
For example, the unconditional jump has an opcode of 0xF0 and therefore is class 3 and cannot contain a secondary instruction.

|Primary opcode|Instruction class|
|--------------|--------------------|
| <= 0x7F | Class 1: two opcodes|
| 0x80 - 0xBF | Class 2: two primary opcodes|
| >= 0xC0 | Class 3: one primary opcode|

In class 2, the first primary instruction is the same as the class 1 instruction with 0x80 subtracted from the opcode. For example, a primary opcode of 0xB9 performs the same operation as 0x39 (0xB9 - 0x80).
The second primary instruction is the same as the class 1 instruction with 0x40 added to the opcode. For example, an instruction of 0xBE2C3013 has a second primary opcode of 0x2C which performs the same operation as 0x6C.

## Instruction word format
Class 1:
|-|Primary opcode|Primary arguments|Secondary opcode|Secondary arguments|Addressing mode|Addressing/flags|
|-|--------------|-----------------|----------------|-------------------|---------------|----------------|
|bits|31:24      |23:22            |21:16           |15:14              |13:12          |11:0            |

Class 2:
|-|Primary opcode|Primary arguments|Primary 2 opcode|Primary 2 arguments|Addressing mode|Addressing/flags|
|-|--------------|-----------------|----------------|-------------------|---------------|----------------|
|bits|31:24      |23:22            |21:16           |15:14              |13:12          |11:0            |

Class 3:
|-|Primary opcode|Primary arguments/immediate value|
|-|--------------|---------------------------------|
|bits|31:24|23:0|

It's hard to make any sort of generalisations about class 3 instructions as most of them load immediate data and thus don't have addressing.

## Opcode map
Where 'M' means MAC accumulator, 'A' means ALU accumulator, 'D' means DMEM, 'C' means CMEM, 'ixx' means immediate. Instructions marked ? are used in known programs, but the exact function is unknown.

|-|x0|x1|x2|x3|x4|x5|x6|x7|x8|x9|xA|xB|xC|xD|xE|xF|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|0x|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>MOVU D, A</sub>|<sub>MOVU C, A</sub>|<sub>MOVU A, A</sub>|<sub>MOVU M, A</sub>|<sub>CPML D, A</sub>|<sub>CPML C, A</sub>|<sub>CPML A</sub>|<sub>CPLM M, A</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|1x|<sub>MOV D, A</sub>|<sub>MOV C, A</sub>|<sub>MOV A, A</sub>|<sub>MOV M, A</sub>|<sub>INC D, A</sub>|<sub>INC C, A</sub>|<sub>INC A</sub>|<sub>INC M, A</sub>|<sub>DEC D, A</sub>|<sub>DEC  C, A</sub>|<sub>DEC A</sub>|<sub>DEC M, A</sub>|<sub>SHACC</sub>|<sub>ZACC</sub>|<sub>DMOV</sub>|<sub>ZACC?</sub>|
|2x|<sub>ADD D, A</sub>|<sub>ADD D, M, A</sub>|<sub>ADD C, A</sub>|<sub>ADD C, M, A</sub>|<sub>SUB D, A</sub>|<sub>SUB D, M, A</sub>|<sub>SUB C, A</sub>|<sub>SUB C, M, A</sub>|<sub>AND D, A, A</sub>|<sub>AND D, M, A</sub>|<sub>AND C, A, A</sub>|<sub>AND C, M, A</sub>|<sub>OR D, A, A</sub>|<sub>OR D, M, A</sub>|<sub>OR C, A, A</sub>|<sub>OR C, M, A</sub>|
|3x|<sub>XOR D, A, A</sub>|<sub>XOR  D, M, A</sub>|<sub>XOR C, A, A</sub>|<sub>XOR C, M, A</sub>|<sub>CMP A, D</sub>|<sub>CMP M, D</sub>|<sub>CMP A, C</sub>|<sub>CMP M, C</sub>|<sub>?</sub>|<sub>WRE/RDE</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>ADD C, D, A</sub>|<sub>AND C, D, A</sub>|<sub>XOR C, D, A</sub>|<sub>NOP</sub>|
|4x|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>MPYLO D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>MPYLO D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>MPYLO D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>MPYLO D, M</sub>|
|5x|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|
|6x|<sub>MACl C, A</sub>|<sub>MACl C, A</sub>|<sub>MACl D, A</sub>|<sub>MACl D, A</sub>|<sub>MACl C, A</sub>|<sub>MACl C, A</sub>|<sub>MACl D, A</sub>|<sub>MACl D, A</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|
|7x|<sub>MACl C, D</sub>|<sub>MACl C, D</sub>|<sub>SHMAC</sub>|<sub>ZMACC?</sub>|<sub>ZMACC</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>LMHC D/A</sub>|<sub>LMHC C/A</sub>|<sub>LMH D/A</sub>|<sub>LMH C/A</sub>|<sub>LML D/A</sub>|<sub>LML C/A</sub>|<sub>NOP</sub>|<sub>NOP</sub>|
|8x|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|9x|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Ax|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Bx|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Cx|<sub></sub>|<sub>MOV i12, x</sub>|<sub>MOV i12, i12, DA</sub>|<sub>MOV i12, i12, DIR</sub>|<sub>MOV i12, i12, CA</sub>|<sub>MOV i12, i12, CIR</sub>|<sub>LRIAE i12, i12, CA</sub>|<sub>MOV i12, i12, DCIRC</sub>|<sub>MOV i12, i12, CCIRC</sub>|<sub></sub>|<sub>MOV i24, A</sub>|<sub>MOV i24, A</sub>|<sub>MOV i24, CR0</sub>|<sub>MOV i24, CR1</sub>|<sub>MOV i24, CR2</sub>|<sub>MOV i24, CR3</sub>|
|Dx|<sub></sub>|<sub></sub>|<sub>??</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>PW</sub>|<sub>PW</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Ex|<sub>RPTK</sub>|<sub></sub>|<sub>RPTK</sub>|<sub>RPTK</sub>|<sub>RPTB</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>RET</sub>|<sub></sub>|<sub>RETI</sub>|<sub></sub>|
|Fx|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub></sub>|<sub></sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|

## Oddities

Primary instruction 1D with bit 23 set stores DMEM + GMEM into ACC, but with GMEM addressed by the DMEM address. This addition doesn't respect saturation logic, and doesn't set the overflow flag. I think this is weird enough that it's possible this instruction is not an intentional part of the design.

Primary instruction 1E with bit 22 set loads ACC1 with GMEM and ACC2 with DMEM. Both memories are addressed by the DMEM address (thus GOFF is ignored).

Primary instruction 1F with bit 23 set does 1 step of a division algorithm, dividing ACC2:ACC1 by DMEM. This instruction can be repeated 24 times to do a full divide.

Primary instruction D2 appears to stop DSP execution when there's activity on the host interface. Needs more exploration.