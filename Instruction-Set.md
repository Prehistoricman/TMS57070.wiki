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