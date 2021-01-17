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
|0x|NOP||||MOVU D, A|MOVU C, A|MOVU A, A|MOVU M, A|CPML D, A|CPML C, A|CPML A|CPLM M, A|||||
|1x|MOV D, A|MOV C, A|MOV A, A|MOV M, A|INC D, A|INC C, A|INC A|INC M, A|DEC D, A|DEC  C, A|DEC A|DEC M, A|SHACC|ZACC|?|ZACC?|
|2x|ADD D, A|ADD D, M, A|ADD C, A|ADD C, M, A|SUB D, A|SUB D, M, A|SUB C, A|SUB C, M, A|AND D, A|AND A, A|AND C, A|AND M, A|OR D, A|OR  A, A|OR C, A|OR M, A|
|3x|XOR D, A|XOR  A, A|XOR C, A|XOR M, A|CMP A, D|CMP M, D|CMP A, C|CMP M, C|?|WRE/RDE|||ADD C, D, A|AND C, D, A|XOR C, D, A||
|4x|MPY C, A|MPY C, A|MPY C, D|SHM D, M|MPY C, A|MPY C, A|MPY C, D|SHM D, M|MPY C, A|MPY C, A|MPY C, D|SHM D, M|MPY C, A|MPY C, A|MPY C, D|SHM D, M|
|5x|MAC C, A|MAC C, A|MAC D, A|MAC D, A|||||||||MAC C, A|MAC C, A|MAC D, A|MAC D, A|
|6x|MPY C, A|MPY C, A|MPY D, A|MPY D, A|||||||||MAC C, D|MAC C, D|MAC C, D|MAC C, D|
|7x|MPY ?||SHMAC|ZMACC?|ZMACC||||LMH D/A|LMH C/A|LMHC D/A|LMHC C/A|LML D/A|LML C/A|||
|8x|?|||||||?|||?||||||
|9x|?|?||?|||||||||?|?|||
|Ax|||?||?||?||||||||||
|Bx|||||?||?|||?|||||?||
|Cx||MOV i12, x|MOV i12, i12, DA|MOV i12, i12, CA|MOV i12, i12, DIR|MOV i12, i12, CIR|?|?|?||MOV i24, A|MOV i24, A|MOV i24, CR0|MOV i24, CR1|MOV i24, CR2|MOV i24, CR3|
|Dx|||||||||?|?|||||||
|Ex|RPTK||||RPTB||||||||RET||RETI||
|Fx|JMP|JMP|JMP|JMP|JMP|JMP|||CALL|CALL|CALL|CALL|CALL|CALL|CALL|CALL|