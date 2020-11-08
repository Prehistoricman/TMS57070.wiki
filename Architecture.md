# Overview
### Memories
The 57070 uses a Harvard Architecture with 4 data buses. Each bus can act independently, allowing many combinations of parallel data operations, and each is assigned to its own data storage.

External memory is supported in SRAM or DRAM form. The parallel data port has up to 12-bit addressing and 24-bit data, but not simultaneously. See the pin description in the 'TMS57070 basic info.pdf' document.

### Arithmetic
The 57070 has an ALU with two 24-bit output registers. There is also a multiply and accumulate unit (MAC) with two 52-bit output registers. The ALU and MAC both support saturation arithmetic.

Arithmetic is fixed-point 2's complement. In any 24-bit word, there is one sign bit (the MSb) and 23 fractional bits; limiting the value to be in the range -1.0 <= x < +1.0. In the MAC's 52-bit word, there are 4 integer bits and 48 fractional bits and can thus count outside the 24-bit range. The MAC has an output shifter to allow access to those higher bits.

### Serial audio I/O
There are 2 input ports and 3 output ports, each having left and right channels. There are programmable controls for the data format.

### Host interface
The host interface is a serial interface to a host processor. The host processor is expected to upload the DSP's program and can manage its coefficient memory. There are separate input and output pins, and each has its own clock input.

Using the host interface, the host processor can:
* Send bulk data to PMEM
* Send bulk data to CMEM
* Pause the DSP
* Query the DSP for data
* Write to CMEM
* Send data for PMEM update

### Processor
The 57070 core is specified to run at a maximum clock of 25MHz (40ns). There are 4 x 24-bit control registers that can configure the internal and external memories, the serial IO format, and arithmetic modes. The instruction set is custom made by TI in Japan, with long 32-bit instructions containing up to 2 opcodes. There is a 4-stage pipeline and a hardware stack with a depth of 4. Single instruction and multi-instruction loops can be pipelined using the special repeat instructions.

### Debug
There is a full JTAG port, as well as two emulation pins EMU0 and EMU1, and 4 test mode pins.

# Memories
TODO

# Arithmetic
## ALU
The ALU contains a 24-bit arithmetic unit, an optional output clamp (saturation arithmetic), a latching overflow flag, an input negator, and two 24-bit output registers. Inputs to the ALU can come from the ALU itself, CMEM, DMEM, the MAC accumulators, and PMEM. The ALU can perform the following operations:
* Addition and subtraction
* Bitwise operations: OR, XOR, AND, NOT
* Left and right shifts by 1
* Compare

## MAC
The MAC unit consists of a 52-bit multiplier and accumulator, two 25-bit inputs, an optional output clamp, a latching overflow flag, an output negator, and two 52-bit output registers. Input to the MAC can come from CMEM, DMEM, and the ALU's accumulators. The MAC can perform the following operations:
* Multiplication (signed and unsigned)
* Multiplication and accumulation (signed and unsigned)
* Left and right shifts by 1

When an input is used in the unsigned mode, the value lies in the range 0 <= x < 2 where 0xFFFFFF is the largest value.

# Serial audio I/O
TODO

# Host interface
## Physical layer
The host interface consists of the following pins:
| Pin name | I/O | Purpose |
|----------|:---:|---------|
| ~CS      | I   | Host interface chip select |
| HR       | I   | Serial data input |
| HRBCK    | I   | Serial data input clock |
| HRS      | I   | Serial data input frame sync (optional) |
| HX       | O   | Serial data output |
| HXBCK    | I   | Serial data output clock |
| HXS      | I   | Serial data output frame sync (optional) |
| HDIR     | I   | Serial data direction |
| HBCKS    | I   | Host interface clock active edge select |
| ~DRDY    | O   | Active-low data ready flag |
| ~EMPTY   | O   | Active-low data input buffer empty flag |

~CS should be pulled low to activate the host interface. At this point, the DSP will respond to clocks on the HRBCK and HXBCK pins, and the HX output will become driven (TODO: needs confirmation).

HBCKS low corresponds to a rising active clock edge, and high corresponds to a falling active clock edge.

HDIR is low in typical applications and I don't know what it does.

~DRDY is low when the DSP's program has output data to the HIR register that hasn't been read out yet. TODO: confirm this

## Opcodes
The host interface accepts an 8-bit opcode and may take some number of arguments.
| Opcode | Operation | Arguments | Notes |
|--------|-----------|-----------|-------|
| 00     | Unknown, used in the Line6 POD |
| 02     | PMEM word update | 1 x 32-bit program word | Often proceeds a '10' opcode to perform the update. Address is not specified and update is not immediate. TODO: explain this elsewhere |
| 03     | CMEM word update | Any number of the following: 1 x 16-bit address, 1 x 24-bit data | |
| 04     | Program PMEM | 4 x 24-bit control registers, then up to 512 x 32-bit words to write to PMEM | Not often used. |
| 05     | Program CMEM | Up to 256 x 24-bit words to write to CMEM. | |
| 08     | Appears to be a pause mode | None | Used in the Line6 POD. Mostly unexplored. Pause mode is exited upon further host interface activity. |
| 0C     | Program PMEM and clear CMEM | 4 x 24-bit control registers, then up to 512 x 32-bit words to write to PMEM | Typically used before 05 opcode. |
| 0D     | Program CMEM and clear PMEM | Up to 256 x 24-bit words to write to CMEM | Not often used. |
| 10     | Trigger host interface interrupt (HIR) | None | Application can do whatever it wants here, such as PMEM update or CMEM read-out. |

All bytes that are sent to and received from the DSP are in LSB-first format. In the case of multi-byte values, the MSbyte comes first.

# Processor
## Control registers
Byte/bit position notation example:
~~~~
  0x123456 = 
  12       34       56
  00010010 00110100 01010110
  byte 2   byte 1   byte 0
  bit 0--^ bit 0--^ bit 0--^
~~~~

### CR0
This register appears to be about the serial audio interface properties. The XP100 uses a value of 0xAA9BAD during programming.

Byte 1
* Bit 1 swaps the left/right inputs of AR1 (at least)
* Bits 4 and 7 are some kind of output order (either byte order or bit order)

Byte 2
* Value doesn't appear to matter to the function of the XP100. Possibly this is for the other 2 input channels or the other 4 output channels.

### CR1
This register is related to the arithmetic units. The XP100 uses a value of 0x810100 during programming.

Byte 0
* Bit 0 is the latched accumulator overflow flag
* Bit 1 is related to the accumulator
* Bit 2 could be "was the last accumulator result zero?"
* Bit 3 could be "was the last multiply result zero?"
* Bits 4/5/6 are related to MAC overflow

Byte 1
* Bit 0 is the accumulator overflow clamp enable (AOVM)
* Bit 2 is related to MAC overflow
* Bits 5:4 determine the MAC output shifter mode (MOSM)
  * 0 = 0 shift
  * 1 = 2-bit left shift
  * 2 = 4-bit left shift
  * 3 = 8-bit right shift

Byte 2
* Bit 0 is the MAC overflow clamp enable (MOVM)
* Bit 3 selects between DMEM and CMEM for memory extension
* Bit 4 enables memory extension via GMEM

### CR2
This register is for interrupt masking. The XP100 uses a value of 0x32FA00 during programming.

Byte 1
* Bit 0 enables the ARI1 interrupt when cleared (audio samples on port 1 ready)
* Bit 2 enables the host interface interrupt when cleared
* Bit 3 enables the INT1 interrupt when cleared (external interrupt)
* Bit 4 enables the ARI2 interrupt when cleared (audio samples on port 2 ready)

### CR3
This register controls the data and address bus sizes for external memory. The XP100 uses a value of 0xE00000 during programming.

The following combinations are not allowed:
* 24-bit wide data and 16-bit wide bus
* 16-bit wide data and 12-bit wide bus

Byte 2
* Bit 0 controls the external RAM word width (0 = 16-bit, 1 = 24-bit)
* Bits 2:1 control the external RAM bus width
  * 0 = 4-bit
  * 1 = 8-bit
  * 2 = 12-bit
  * 3 = 16-bit
  * A wider bus results in faster reading from XMEM

## Interrupt vectors
| Vector | Address (hex) | Notes |
|--------|---------------|-------|
| RESET | 00 |
| ARI1 | 01 | Serial audio input buffer on port 1 (pin AR1) ready |
| ARI2 | 02 | Serial audio input buffer on port 2 (pin AR2) ready |
| HIR | 05 | Host interface request interrupt |
| INT1 | 06 | External interrupt 1 |
| ??? | 09 | Last interrupt vector |

Typically, a vector that is used will have a jump instruction on it to go to the interrupt handler. Any vector that is unused usually jumps to an infinite loop, but this is not necessary.

There is a limited amount of state that the hardware can store and restore when handling an interrupt. For example, it does not store the accumulator values (according to code snippets), but it does store the CA register values. TODO: which exactly are stored?

The hardware stack has 4 levels. It's not clear if this is just for storing return addresses of calls, or if it stores register states in the case of overlapping interrupt handling.

## Registers
| Register name | Width (bits) | Purpose |
|---------------|--------------|---------|
| CA1 & CA2 | 12 | CMEM addressing registers. These are used in the indirect CMEM addressing modes and can be post-incremented with either 1 or CIR1 or CIR2 values |
| CIR1 & CIR2 | 12 | CMEM address incrementing registers. These can be used to modify the CMEM pointers mentioned above. |
| DA1 & DA2 | 12 | DMEM addressing registers. These are used in the indirect DMEM addressing modes and can be post-incremented with either 1 or DIR1 or DIR2 values |
| DIR1 & DIR2 | 12 | DMEM address incrementing registers. These can be used to modify the DMEM pointers mentioned above. |
| ACC1 & ACC2 | 24 | ALU accumulators. |
| MACC1 & MACC2 | 52 | MAC accumulators. When referenced in loads and stores, this refers to the upper 24 bits of the MACCs. |
| MACC1L & MACC2L | 24 | Notation for the lower 24 bits of the MACCs. |
| CR0, CR1, CR2, CR3 | 24 | Control registers. |
| AR1R & AR1L | 24 | Serial audio input registers, port 1, right and left. |
| AR2R & AR2L | 24 | Serial audio input registers, port 2, right and left. |
| AX1R & AX1L | 24 | Serial audio output registers, port 1, right and left. |
| AX2R & AX2L | 24 | Serial audio output registers, port 2, right and left. |
| AX3R & AX3L | 24 | Serial audio output registers, port 3, right and left. |
| XRD | 24 | External memory read register. This contains the contents of the last read from XMEM. |
| HIR | 24 | Host interface register. The DSP sets this and it can be read out over the host interface. |