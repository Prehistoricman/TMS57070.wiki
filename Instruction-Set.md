# Instruction Description
## Parallel execution of instructions
As is common in DSPS, multiple instructions can be executed in a single cycle. In the case of the TMS57070, there are up to two opcodes per PMEM word. If there is a secondary instruction, it is executed first. In general, the primary instruction performs calculations and the secondary instruction transfers data.

## 