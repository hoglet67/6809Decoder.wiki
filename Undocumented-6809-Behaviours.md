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
On the 6809 the correction factor is calcuated as expected in all cases, see [Atkinson page 56](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf#page=56) for details:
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
