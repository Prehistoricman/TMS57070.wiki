# Instruction Description
## Overview
As is common in DSPs, multiple instructions can be executed in a single cycle. In the case of the TMS57070, there are up to two opcodes per PMEM word. If there is a secondary instruction, it is executed first. In general, the primary instruction performs calculations and the secondary instruction transfers data. Data bus collisions appear to be impossible in this architecture, given that only the secondary instruction may write to memory.

The core first decodes the primary instruction and checks it against 0x7F. Primary opcodes greater than this may only have a single instruction. Others have both primary and secondary. For example, the unconditional jump has an opcode of 0xF0 and therefore cannot contain a secondary instruction.

|Primary opcode|Instruction category|
|--------------|--------------------|
| <= 0x7F | Category 1: two opcodes|
| > 0x7F | Category 2: one opcode|

## Instruction word format
Category 1:
|-|Primary opcode|Primary arguments|Secondary opcode|Secondary arguments|Addressing|
|-|--------------|-----------------|----------------|-------------------|----------|
|bits|31:24|23:22|21:16|15:14|13:0|

Category 2:
|-|Primary opcode|Primary arguments|???|Addressing|
|-|--------------|-----------------|---|----------|
|bits|31:24|23:19|??|13:0|

It's hard to make any sort of generalisations about category 2 instructions as most are not used in the wild. Many that are known load immediate data and thus don't have addressing.

## Opcode map
Where 'M' means MAC accumulator, 'A' means ALU accumulator, 'D' means DMEM, 'C' means CMEM, 'ixx' means immediate. Instructions marked ? are used in known programs, but the exact function is unknown.

|-|x0|x1|x2|x3|x4|x5|x6|x7|x8|x9|xA|xB|xC|xD|xE|xF|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|0x|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>MOVU D, A</sub>|<sub>MOVU C, A</sub>|<sub>MOVU A, A</sub>|<sub>MOVU M, A</sub>|<sub>CPML D, A</sub>|<sub>CPML C, A</sub>|<sub>CPML A</sub>|<sub>CPLM M, A</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|1x|<sub>MOV D, A</sub>|<sub>MOV C, A</sub>|<sub>MOV A, A</sub>|<sub>MOV M, A</sub>|<sub>INC D, A</sub>|<sub>INC C, A</sub>|<sub>INC A</sub>|<sub>INC M, A</sub>|<sub>DEC D, A</sub>|<sub>DEC  C, A</sub>|<sub>DEC A</sub>|<sub>DEC M, A</sub>|<sub>SHACC</sub>|<sub>ZACC</sub>|<sub>?</sub>|<sub>ZACC?</sub>|
|2x|<sub>ADD D, A</sub>|<sub>ADD D, M, A</sub>|<sub>ADD C, A</sub>|<sub>ADD C, M, A</sub>|<sub>SUB D, A</sub>|<sub>SUB D, M, A</sub>|<sub>SUB C, A</sub>|<sub>SUB C, M, A</sub>|<sub>AND D, A, A</sub>|<sub>AND D, M, A</sub>|<sub>AND C, A, A</sub>|<sub>AND C, M, A</sub>|<sub>OR D, A, A</sub>|<sub>OR D, M, A</sub>|<sub>OR C, A, A</sub>|<sub>OR C, M, A</sub>|
|3x|<sub>XOR D, A, A</sub>|<sub>XOR  D, M, A</sub>|<sub>XOR C, A, A</sub>|<sub>XOR C, M, A</sub>|<sub>CMP A, D</sub>|<sub>CMP M, D</sub>|<sub>CMP A, C</sub>|<sub>CMP M, C</sub>|<sub>?</sub>|<sub>WRE/RDE</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>ADD C, D, A</sub>|<sub>AND C, D, A</sub>|<sub>XOR C, D, A</sub>|<sub>NOP</sub>|
|4x|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>SHM D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>SHM D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>SHM D, M</sub>|<sub>MPY C, A</sub>|<sub>MPY C, A</sub>|<sub>MPY C, D</sub>|<sub>SHM D, M</sub>|
|5x|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|<sub>MAC C, A</sub>|<sub>MAC C, A</sub>|<sub>MAC D, A</sub>|<sub>MAC D, A</sub>|
|6x|<sub>MACl C, A</sub>|<sub>MACl C, A</sub>|<sub>MACl D, A</sub>|<sub>MACl D, A</sub>|<sub>MACl C, A</sub>|<sub>MACl C, A</sub>|<sub>MACl D, A</sub>|<sub>MACl D, A</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|<sub>MAC C, D</sub>|
|7x|<sub>MACl C, D</sub>|<sub>MACl C, D</sub>|<sub>SHMAC</sub>|<sub>ZMACC?</sub>|<sub>ZMACC</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>NOP</sub>|<sub>LMHC D/A</sub>|<sub>LMHC C/A</sub>|<sub>LMH D/A</sub>|<sub>LMH C/A</sub>|<sub>LML D/A</sub>|<sub>LML C/A</sub>|<sub>NOP</sub>|<sub>NOP</sub>|
|8x|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|9x|<sub>?</sub>|<sub>?</sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|
|Ax|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Bx|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>?</sub>|<sub></sub>|
|Cx|<sub></sub>|<sub>MOV i12, x</sub>|<sub>MOV i12, i12, DA</sub>|<sub>MOV i12, i12, DIR</sub>|<sub>MOV i12, i12, CA</sub>|<sub>MOV i12, i12, CIR</sub>|<sub>?</sub>|<sub>?</sub>|<sub>?</sub>|<sub></sub>|<sub>MOV i24, A</sub>|<sub>MOV i24, A</sub>|<sub>MOV i24, CR0</sub>|<sub>MOV i24, CR1</sub>|<sub>MOV i24, CR2</sub>|<sub>MOV i24, CR3</sub>|
|Dx|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>PW</sub>|<sub>PW</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|
|Ex|<sub>RPTK</sub>|<sub></sub>|<sub>RPTK</sub>|<sub>RPTK</sub>|<sub>RPTB</sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub></sub>|<sub>RET</sub>|<sub></sub>|<sub>RETI</sub>|<sub></sub>|
|Fx|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub>JMP</sub>|<sub></sub>|<sub></sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|<sub>CALL</sub>|