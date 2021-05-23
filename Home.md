### Welcome to the TMS57070 wiki!
Here you will find my documentation for this DSP. Almost all knowledge has been acquired through reverse-engineering, since there is no public user guide for this chip.

# Summary
The TMS57070 is a 24-bit fixed-point DSP released by Texas Instruments (Japan) in the late 90s and produced until the early 2000s. It was marketed as a DASP, 'Digital Audio Signal Processor', intended for audio filtering and effects. It has a unique host interface to the host processor, which is required due to there being no on-board ROM or flash. There are 4 memories: program memory (512 x 32-bit), data memory (256 x 24-bit), coefficient memory (256 x 24-bit), and general memory (256 x 24-bit).

Here's an incomplete list of the products that used it:
* Allen&Heath PA series (mixer)
* DBX DDP (studio compressor)
* Digitech XP series (guitar effects pedals)
* Digitech GSP2101, GSP2112 (studio multi-effects processors)
* Hammon Leslie 2101, 2102 (rotary speaker)
* Johnson JM60, JM150, JM250 (guitar amplifiers)
* Korg AX1500G, AX1000G (guitar multi-effects pedals)
* Korg ElecTribe S (ES-1) (sampler)
* Korg CX3 (keyboard organ)
* Line6 POD, POD2 (guitar multi-effects)
* Line6 Spider 212, AxSys 212, Flextone 2 (guitar amplifiers)
* Oberheim OB-12 (synthesizer)
* Studer OnAir 1000, 2000M2 (mixers)
* Tascam DA-98 (multi-track recorder)
* Tascam TM-D8000 (mixer)
* Technics SX-KN1600, SX-KN1400, SX-KN2400 (keyboards)
* Quasimidi Sirius (synthesizer)

# Why?
I got fascinated by this processor after finding it in the Digitech XP100 (which I learned about from being a Jack White fan). A specialised processor with a custom (and secret) instruction set is simply begging to be reverse-engineered.

Besides that, a few people have had the desire to emulate this DSP due to its use in some well-known (and expensive) products. There are also some rumours out there that this processor is not programmable and just has a bunch of built-in presets, which is super false.

# How?
I bought a Digitech XP100 and ripped apart the host processor's firmware. It was fairly simple and easy to read, thanks to the 8051 processor. It was clear that a lot of data was being dumped into the DSP and it was easy to spot the 24-bit writes to CMEM. From there, I could narrow down what instructions used what parts of CMEM. After lots of trial and error, I worked out a few data movement instructions and worked my way up from there.

I started mass-classifying instructions by writing a test program that would establish a known state, execute an instruction, and then report that state back to my PC. Using this, I built up a few megabytes of operational data of all instructions in all the TMS57070 programs I found. By changing the known state, I can determine all of the input variables to the instruction and how they affect the outputs.