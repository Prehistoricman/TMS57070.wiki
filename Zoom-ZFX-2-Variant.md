The Zoom ZFX-2 is a TI TMS57070 is disguise. It features a slightly different pinout and a scrambled bit ordering for PMEM. Since Zoom is a Japanese company and the TMS57070 came out of Japan, the people at TI were willing to make a custom variant specifically for Zoom.

It's not clear what the differences are between the ZFX-2 and ZFX-2L. For my analysis, I looked at a ZFX-2L in a Zoom GFX-707. Some have said online that the ZFX-2L is a low-cost version of the ZFX-2. Perhaps the 2L is missing the I2C interface.

# PMEM bit scrambling
The PMEM data sent to the ZFX-2 has a scrambled bit ordering. This only applies to the PMEM data itself - not to the host interface opcodes, nor the control register initial values (that will be sent just before PMEM).

To convert from the ZFX-2's scrambled PMEM encoding to TMS57070 instructions, use the following bit mapping table:

|Bit       |7|6|5|4|3|2|1|0|
|----------|-|-|-|-|-|-|-|-|
|ZFX-2 bits|0|4|5|1|3|6|2|7|

Examples:
* This table decodes a 0x33 from the ZFX-2 to a 0xF0 in the TMS57070. This is the unconditional jump instruction opcode.
* This table decodes a 0x7D from the ZFX-2 to a 0xEE in the TMS57070. This is the return-from-interrupt instruction opcode.

I don't know why TI/Zoom would do this. The instruction set appears to be the same when decoded. The ZFX-2 PMEM is clearly 'wrong' when encoded since the jump addresses are also scrambled. It's possible that the ZFX-2 was released in an unfinished state where there was a bug in the digital logic or hookup of the PMEM memory that forced the developers to use a tool to re-order all the bits.

# Pinout
The ZFX-2 pinout can be found in several Yamaha service manuals, such as the EMX 660, EMX 3000, and the EMX 66M. Most of the pins are in slightly different locations compared to the TMS57070.

The ZFX-2 can re-purpose more of its external memory data pins for addressing. The TMS57070 has up to 12-bit addressing, whereas the ZFX-2 can use 20-bit addressing. It's not clear how this extra space can be used because the internal buses only allow for 24-bit addressing, and the address bus is used twice for row and column select (theoretically 40-bit addressing is possible!).

The ZFX-2 does not have INT2 and INT3 which are present on the TMS57070.