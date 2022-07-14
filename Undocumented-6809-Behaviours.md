## Introduction

This page attempts to clarify the behaviour of particular 6809 instructions where the existing documentation is either unclear, or is inconsistent. For example, when the overflow (V) or half-carry flag (H) become undefined after an instruction, what actually happens? What do each of the undefined opcodes actually do?

There is a similar page covering the 6309 [here](Undocumented-6309-Behaviours).

In all cases these behaviours have been validated against original devices, by writing test cases that carefully (sometimes exhaustively) exercised the instruction, then exposed the resultant state by pushing it onto the stack.

## References

The following 6809 references were used in the development of the 6809/6309 Bus Protocol decoder:
* [Motorola 6809E datasheet](http://www.bitsavers.org/components/motorola/_dataSheets/6809E.pdf)
* [Motorola 6809 and Hitachi 6309 Programmer's Reference, by Darren Atkinson](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf)
* [MC6809 Cycle-By-Cycle Performance](http://atjs.mbnet.fi/mc6809/Information/6809cyc.txt)
* [Undocumented 6809 Opcodes](http://dragon32.info/info/undocops.html)

More general references:
* [The 6809 Part 1: Design Philosophy, Part 2: Instruction Set Dead Ends, Old Trails and
Apologies](http://www.retro.co.za/6809/documents/Byte_6809_Articles.pdf)

## Half-Carry Flag

The Motorola datasheet states the half-carry flag (H) becomes undefined after the following operations:
- ASLA/ASLB/ASL
- ASRA/ASRB/ASR
- CMPA/CMPB
- NEGA/NEGB/NEG
- SBCA/SBCB
- SUBA/SUBB

(Footnote 8 says: Value of half-carry flag is undefined)

In practice, in all these cases the half-carry flag is unaffected by the operation.

## SEX

The Motorola datasheet states the SEX instruction clears the overflow flag. That is incorrect, the overflow flag is unaffected.

## DAA

The DAA operation perform the decimal adjust by adding a correction factor:
```
ACCA = ACCA + correction
```
The correction factor is calcuated as expected in all cases, see [Atkinson page 56](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf#page=56) for details:
```
int correction = 0x00;
if (H == 1 || (ACCA & 0x0f) > 0x09) {
   correction |= 0x06;
}
if (C == 1 || (ACCA & 0xf0) > 0x90 || ((ACCA & 0xf0) > 0x80 && (ACCA & 0x0f) > 0x09)) {
   correction |= 0x60;
}
```

The Motorola datasheet states the overflow flag (V) is cleared after DAA.

In practice the overflow flag is updated as follows:
```
V = (the C new value) XOR (the new bit 7 of ACCA)
```
## Undocumented Base-page Opcodes

The best description of undocumented 6809 opcodes is [Atkinson page 153](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf#page=153)


### XHCF (Halt-and-Catch-Fire)

Opcodes:
* 0x14 - XHCF (runs until RESET)
* 0x15 - XHCF (runs until RESET)
* 0xCD - XHCF (runs until RESET)

After executing this instruction, the processor enters a test mode where the address is incremented by one each cycle, staring at the current program counter value. The mode cannot be interrupted, except by a RESET. 

All three varient of HCF appear identical, and any prefix ignored.

### X18

Opcodes:
* 0x18 - X18 (3 cycles)

Flags:
* H = I
* Z = V
* all other flags cleared

### XNOP

Opcodes:
* 0x1B - XNOP (2 cycles)

This instruction behaves the same as NOP (0x12)

### XANDC

Opcodes:
* 0x3B - XANDC #immediate8 (4-cycles)

This instruction behaves like a 4-cycle version of ANDC

### XRES

Opcode:
* 0x3E - XRESET (19 cycles)

This instruction is similar to SWI, except the RESET vector (0xFFFE/F) is used to determine the next PC value.

Flags:
* F = 1
* I = 1
* all other flags unchanged

Note: unlike SWI, this instruction does not set E in the flags in the pushed machine state to indicate the entire machine state has been saved.

Bus cycles:
* cycle 1 - read opcode (0x3E)
* cycle 2 - read PC + 1
* cycle 3 - dead cycle
* cycle 4 - write PCL to system stack
* cycle 5 - write PCH to system stack
* cycle 6 - write UL to system stack
* cycle 7 - write UH to system stack
* cycle 8 - write YL to system stack
* cycle 9 - write YH to system stack
* cycle 10 - write XL to system stack
* cycle 11 - write XH to system stack
* cycle 12 - write DP to system stack
* cycle 13 - write ACCA to system stack
* cycle 14 - write ACCB to system stack
* cycle 15 - write CC to system stack (note: E is not explicitely)
* cycle 16 - dead cycle
* cycle 17 - read 0xFFFE
* cycle 18 - read 0xFFFF
* cycle 19 - dead cycle

### NEG

Opcodes:
* 0x01 - NEG direct
* 0x41 - NEGA
* 0x51 - NEGB
* 0x61 - NEG indexed
* 0x71 - NEG extended

These are exact aliases of the documented NEG instruction,  i.e. bit 0 of the opcode is ignored when decoding NEG.

### XNC

Opcodes:
* 0x02 - XNC direct
* 0x42 - XNCA
* 0x52 - XNCB
* 0x62 - XNC indexed
* 0x72 - XNC extended

The XNC instruction behaves like NEG if C=0 or COM if C=1;

### LSR

Opcodes:
* 0x05 - LSR direct
* 0x45 - LSRA
* 0x55 - LSRB
* 0x65 - LSR indexed
* 0x75 - LSR extended

These are exact aliases of the documented LSR instruction,  i.e. bit 0 of the opcode is ignored when decoding LSR.

### XDEC

Opcodes:
* 0x0B - XDEC direct
* 0x4B - XDECA
* 0x5B - XDECB
* 0x6B - XDEC indexed
* 0x7B - XDEC extended

These are similar to the documented DEC instruction, except that the carry flag is modified.

### CLRA/B

Opcodes:
* 0x4E - CLRA
* 0x4E - CLRB

These are exact aliases of the documented CLRA/B instruction,  i.e. bit 0 of the opcode is ignored when decoding CLRA/B.

### Store Immediate

Opcodes:
* 0x87 - STA #immediate8
* 0x8F - STB #immediate8
* 0xC7 - STD #immediate16
* 0xCF - STU #immediate16

These instructions are only partly functional.

Opcode 0x87 is STA #immediate8 (2 cycles):
* cycle 1 = read opcode (0x87)
* cycle 2 = read the 8-bit immediate operand (and discard the value)

Opcode 0x8F is STB #immediate8 (2 cycles):
* cycle 1 = read opcode (0x8F)
* cycle 2 = read the 8-bit immediate operand (and discard the value)

Opcode 0xC7 is STX #immediate16 (3 cycles):
* cycle 1 = read opcode (0xC7)
* cycle 2 = read MSB of the 16-bit immediate operand (and discard the value)
* cycle 3 = write LSB of the 16-bit immediate operand with the LSB of the X register

Opcode 0xCF is STU #immediate16 (3 cycles):
* cycle 1 = read opcode (0xCF)
* cycle 2 = read MSB of the 16-bit immediate operand (and discard the value)
* cycle 3 = write LSB of the 16-bit immediate operand with the LSB of the U register

Flags:
* N = 1
* Z = 0
* V = 0
* everything else unchanged

## Undocumented Page-2 Opcodes

The undocumented Page-2 opcodes generally behave as the unprefixed opcode, with the additional cycle for processing and discarding the 0x10 prefix. There are a few exceptions where the prefix does trigger different behaviour:

Opcode 0x10 0x20 is LBRA relative_16 (Long Branch Always).

Opcode 0x10 0x3E aliases to SWI2 (0x10 0x3F).

Opcode 0x10 0x8F is STY #immediate16 (4 cycles):
* cycle 1 = read prefix (0x10)
* cycle 2 = read opcode (0xCF)
* cycle 3 = read MSB of the 16-bit immediate operand (and discard the value)
* cycle 4 = write LSB of the 16-bit immediate operand with the LSB of the Y register

Opcode 0x10 0xCF is STS #immediate16 (4 cycles):
* cycle 1 = read prefix (0x10)
* cycle 2 = read opcode (0xCF)
* cycle 3 = read MSB of the 16-bit immediate operand (and discard the value)
* cycle 4 = write LSB of the 16-bit immediate operand with the LSB of the S register

Opcode 0x10 0xC3 is XADDD #immediate16.

Opcode 0x10 0xD3 is XADDD direct.

Opcode 0x10 0xE3 is XADDD indirect.

Opcode 0x10 0xF3 is XADDD extended.

XADDD behaves the same as unprefixed ADDD instruction, except that the result is not written back to D. It could also be thought of as a CMPD where the ALU is set to ADD16 rather than SUB16.

## Undocumented Page-3 Opcodes

The undocumented Page-3 opcodes generally behave as the unprefixed opcode, with the additional cycle for processing and discarding the 0x11 prefix. There are a few exceptions where the prefix does trigger different behaviour:

Opcode 0x11 0x3E is XFIRQ. This instruction behaves the same as the unprefixed XRES, except it take an additional cycle, and uses the FIRQ vector):

Opcode 0x11 0xC3 is XADDU #immediate16.

Opcode 0x11 0xD3 is XADDU direct.

Opcode 0x11 0xE3 is XADDU indirect.

Opcode 0x11 0xF3 is XADDU extended.

XADDU performs a 16-bit add of the operand with (U | 0xFF00), and sets the Z,N,C,V flags in an identical manner to ADDD. The result is, however, not written back to U.

