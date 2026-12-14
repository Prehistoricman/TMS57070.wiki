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
The IC is built on 0.65µm CMOS technology, utilising a 3.3V or 5V power supply.

### Debug
There is a full JTAG port, as well as two emulation pins EMU0 and EMU1, and 4 test mode pins.

# Clock
The TMS57070 features a PLL clock multiplier on its input, and clock dividers for the DIV8 and DIV512 outputs.

'1' in this table means the high voltage level of 3.3V or 5V.
| CLKM0 | CLKM1 | Multiplication factor |
|--|--|--|
| 0 | 0 | 1x |
| 1 | 0 | 2x |
| 0 | 1 | 3x |
| 1 | 1 | 1x, PLL bypass |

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
The MAC unit consists of a 52-bit multiplier and accumulator, two 25-bit inputs, an optional output clamp, a latching overflow flag, an output negator, an output shifter, and two 52-bit output registers. Input to the MAC can come from CMEM, DMEM, and the ALU's accumulators. The MAC can perform the following operations:
* Multiplication (signed and unsigned)
* Multiplication and accumulation (signed and unsigned)
* Left and right shifts by 1

When an input is used in the unsigned mode, the value lies in the range 0.0 <= x < 2.0 where 0xFFFFFF is the largest value. Otherwise, the range is -1.0 <= x < +1.0.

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
| 00     | Unknown | | Used in the Line6 POD. Can be used to stop waiting of opcodes 0C and 0D. |
| 02     | PMEM word update | 1 x 32-bit program word | Often precedes a '10' opcode to perform the update. Address is not specified and update is not immediate. TODO: explain this elsewhere |
| 03     | CMEM word update | Any number of the following: 1 x 16-bit address, 1 x 24-bit data | The write is actually pending until the DSP reads that word. This makes the chip architecture cheaper because CMEM can be single-port. A pending write will be overwritten by a new one. |
| 04     | Program PMEM and RESET | 4 x 24-bit control registers, then up to 512 x 32-bit words to write to PMEM | Not often used. |
| 05     | Program CMEM and RESET | Up to 256 x 24-bit words to write to CMEM. | |
| 08     | Enter pause mode | None | Used in the Line6 POD. DRAM is refreshed while paused. Pause mode is exited upon further host interface activity. |
| 0C     | Program PMEM and wait | 4 x 24-bit control registers, then up to 512 x 32-bit words to write to PMEM | Typically used before 05 opcode. |
| 0D     | Program CMEM and wait | Up to 256 x 24-bit words to write to CMEM | Not often used. |
| 10     | Trigger host interface interrupt (HIR) | None | Application can do whatever it wants here, such as PMEM update or CMEM read-out. |

All bytes that are sent to and received from the DSP are in LSB-first format. In the case of multi-byte values, the MSbyte comes first.

Bits 3 and 4 of the opcode mean "enter pause" and "fire HIR" respectively. They can be used in combination with the other opcodes.

Bits 5 - 7 don't appear to do anything.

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

Byte 0
* Bit 4 swaps the left/right inputs of AR1 and AR2 OR it's some kind of mono mode

Byte 1
* Bits 4 and 7 are some kind of output order (either byte order or bit order)

Byte 2
* Value doesn't appear to matter to the function of the XP100. Possibly this is for the other 2 input channels or the other 4 output channels.

### CR1
This register is related to the arithmetic units. The XP100 uses a value of 0x810100 during programming.

Byte 0
* Bit 0 'AOV' is the accumulator overflow flag
* Bit 1 'AOVL' is the latched accumulator overflow flag
* Bit 2 'ACCZ' is the accumulator zero flag
* Bit 3 'ACCN' is the accumulator negative flag
* Bit 4 'MOV' is the MACC overflow flag
* Bit 5 'MOVL' is the latched MACC overflow flag
* Bit 6 'MOVR' is the MACC range overflow flag (MAC is < -1.0 or > 1.0)

Bits 4 and 5 are set when the MACC is read as overflowed or when the full 52-bit value overflows/saturates.

Byte 1
* Bit 0 'AOVM' is the accumulator overflow clamp enable
* Bits 1:3 'MRDM' determine the MAC output rounder mode
  * 0 = round to 48 fractional bits
  * 1 = round to 24 fractional bits
  * 2 = round to 20 fractional bits
  * 3 = round to 18 fractional bits
  * 4 = round to 16 fractional bits
  * 5 = round to 16 fractional bits
  * 6 = round to 20 fractional bits (+ some offset)
  * 7 = round to 18 fractional bits (+ some offset)
* Bits 5:4 'MOSM' determine the MAC output shifter mode
  * 0 = 0 shift
  * 1 = 2-bit left shift
  * 2 = 4-bit left shift
  * 3 = 8-bit right shift
* Bits 7:6 'MASM' is the MAC accumulation shifter mode
  * 0 = 0 shift
  * 1 = 2-bit left shift (overrides MACl 24-bit right shift)
  * 2 = 4-bit left shift (overrides MACl 24-bit right shift)
  * 3 = 24-bit right shift (MACl instructions have this built-in)

Byte 2
* Bit 0 'MOVM' is the MAC overflow clamp enable
* Bit 3 'LGMEM' or 'EXTMEM'
  * If EXT is 0: disable GMEM circular addressing
  * If EXT is 1: change memory to be extended from DMEM to CMEM
* Bit 4 'EXT' enables DMEM extension via GMEM
* Bit 5 'LDMEM' disables DMEM circular addressing
* Bit 6 swaps DMEM with GMEM
* Bit 7 'LCMEM' disables CMEM circular addressing

### CR2
This register is for interrupt handling. The XP100 uses a value of 0x30FF00 during programming.

Byte 0 - interrupt flags
* Set high by the hardware when there is an IRQ. Like a typical flag: clear-on-set (and the interrupt handler doesn't get called after clearing)
* Bit 0 ARI1 interrupt flag
* Bit 1 ARI1A interrupt flag
* Bit 2 host interface interrupt flag
* Bit 4 ARI2 interrupt flag
* Bit 5 ARI2A interrupt flag

Byte 1 - interrupt enables
* Bit 0 enables the ARI1 interrupt when cleared
* Bit 1 enables the ARI1A interrupt when cleared
* Bit 2 enables the host HIR when cleared
* Bit 3 enables the INT1 interrupt when cleared
* Bit 4 enables the ARI2 interrupt when cleared
* Bit 5 enables the ARI2A interrupt when cleared

Byte 2
* Bit 1 'FREE' When set, interrupts waiting for service are free to execute
  * Cleared on reset
  * Program must assert this bit to escape reset handler and service interrupts
  * HIISR causes interference/CMEM destruction if this bit is set during the ARISR
* Bit 2 When set, causes volume increase (on both channels)
* Bit 4 Has to be set for everything to function normally... related to XMEM
* Bit 6 When set, causes volume decrease on left channel

### CR3
This register controls the data and address bus sizes for external memory. The XP100 uses a value of 0xE00000 during programming.

The following combinations are not allowed:
* 24-bit wide data and 16-bit wide bus
* 16-bit wide data and 12-bit wide bus

Byte 1
* Bit 7 'LXMEM' disables XMEM circular addressing

Byte 2
* Bit 0 controls the external RAM word width (0 = 16-bit, 1 = 24-bit)
* Bits 2:1 control the external RAM bus width
  * 0 = 4-bit
  * 1 = 8-bit
  * 2 = 12-bit
  * 3 = 16-bit
  * A wider bus results in faster reading from XMEM
* The above two controls affect the total readable XMEM size
* Bits 7:6 control the CAS timing
  * 0 = tCP:20ns tCAS:20ns tRCD:40ns
  * 1 = tCP:20ns tCAS:55ns tRCD:40ns
  * 2 = tCP:20ns tCAS:75ns tRCD:80ns
  * 3 = tCP:75ns tCAS:75ns tRCD:80ns

## Interrupt vectors
| Vector | Address (hex) | Notes |
|--------|---------------|-------|
| RESET | 00 |
| ARI1 | 01 | Serial audio input buffer on port 1 (pin AR1) ready |
| ARI2 | 02 | Serial audio input buffer on port 2 (pin AR2) ready |
| ARI1A | 03 | Serial audio input buffer on port 1 (pin AR1) ready (alternate) |
| ARI2A | 04 | Serial audio input buffer on port 2 (pin AR2) ready (alternate) |
| HIR | 05 | Host interface request interrupt |
| INT1 | 06 | External interrupt 1 |
| INT2 | 07 | External interrupt 2 (unconfirmed) |
| INT3 | 08 | External interrupt 3 (unconfirmed) |
| SW | 09 | Non-maskable software interrupt vector |

Typically, a vector that is used will have a jump instruction on it to go to the interrupt handler. Any vector that is unused usually jumps to an infinite loop, but this is simply auto-generated code (and not necessary).

RESET counts as an interrupt, and therefore clears the FREE bit. Thus, the RESET vector usually jumps to an instruction that will set the FREE bit of CR2 and then an infinite loop. This is so that the DSP can sit in the loop when not servicing an interrupt and that loop can be interrupted.

The alternative interrupts have an unknown purpose. They are related to the AR1 and AR2 buffers for sure, but arrive slightly earlier. Possibly one is buffer not empty and the other buffer full?

The software interrupt is fired by primary instructions D6 and D7. It is non-maskable, and the interrupt handler fires immediately. I haven't seen any product use this feature.

The hardware stack has 4 levels for storing return addresses of calls. TODO: Move this info because it's unrelated to interrupt vectors.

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
| NOISE1 | 24 | LFSR noise source 1. Internally 25 bits with taps at bits 24 and 2. |
| NOISE2 | 24 | LFSR noise source 2. Internally 29 bits with taps at bits 28 and 1. |
| XRD | 24 | External memory read register. This contains the contents of the last read from XMEM. |
| XOFF | 24 | Current XMEM circular addressing offset |
| HIR | 24 | Host interface register. The DSP sets this and it can be read out over the host interface. |
| RPTC | 8 | Repeat counter. Used by the RPTK and RPTB instructions. |
| RPTS | 12 | Repeat start address. Used by RPTB instruction. |
| RPTA | 12 | Repeat end address. Used by RPTB instruction. |
| COFF | 12 | Current CMEM circular addressing offset |
| CCIRC | 12 | CMEM circular addressing region end address |
| DOFF | 12 | Current DMEM circular addressing offset |
| DCIRC | 12 | DMEM circular addressing region end address |
| GOFF | 12 | Current GMEM circular addressing offset |
| PUP | 32 | PMEM update word. Written by host interface and applied by the PW instruction. |