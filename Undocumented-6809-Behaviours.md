## Introduction

The following 6809 references were used in the development of the 6809/6309 Bus Protocol decoder:
* [Motorola 6809E datasheet](http://www.bitsavers.org/components/motorola/_dataSheets/6809E.pdf)
* [Motorola 6809 and Hitachi 6309 Programmer's Reference, by Darren Atkinson](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf}
* [MC6809 Cycle-By-Cycle Performance](http://atjs.mbnet.fi/mc6809/Information/6809cyc.txt)
* [Undocumented 6809 Opcodes](http://dragon32.info/info/undocops.html)

More general references:
* [The 6809 Part 1: Design Philosophy, Part 2: Instruction Set Dead Ends, Old Trails and
Apologies](http://www.retro.co.za/6809/documents/Byte_6809_Articles.pdf)
* 

This page attempts to clarify the behaviour of particular 6809/6309 instructions where the existing documentation is either unclear, or is inconsistent. For example, when the overflow (V) or half-carry flag (H) become undefined after an instruction, what actually happens?



## Half-Carry Flag

The Motorola and Hitachi datasheets state the half-carry flag (H) becomes undefined after the following operations:
- ASLA/ASLB/ASL
- ASRA/ASRB/ASR
- CMPA/CMPB
- NEGA/NEGB/NEG
- SBCA/SBCB
- SUBA/SUBB

(Footnote 8 says: Value of half-carry flag is undefined)

In practice, in all these cases the half-carry flag is unaffected by the operation.

This the 6309 in both emulation and native modes.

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
On the 6309 the correction factor differs from the 6809 when C=1 and ACCA is in the range 80..99:
```
C=1 H=0 A=80 => DAA => 6809:A=E0  6309:A=00
C=1 H=0 A=81 => DAA => 6809:A=E1  6309:A=01
C=1 H=0 A=82 => DAA => 6809:A=E2  6309:A=02
C=1 H=0 A=83 => DAA => 6809:A=E3  6309:A=03
C=1 H=0 A=84 => DAA => 6809:A=E4  6309:A=04
C=1 H=0 A=85 => DAA => 6809:A=E5  6309:A=05
C=1 H=0 A=86 => DAA => 6809:A=E6  6309:A=06
C=1 H=0 A=87 => DAA => 6809:A=E7  6309:A=07
C=1 H=0 A=88 => DAA => 6809:A=E8  6309:A=08
C=1 H=0 A=89 => DAA => 6809:A=E9  6309:A=09
C=1 H=0 A=8A => DAA => 6809:A=F0  6309:A=10
C=1 H=0 A=8B => DAA => 6809:A=F1  6309:A=11
C=1 H=0 A=8C => DAA => 6809:A=F2  6309:A=12
C=1 H=0 A=8D => DAA => 6809:A=F3  6309:A=13
C=1 H=0 A=8E => DAA => 6809:A=F4  6309:A=14
C=1 H=0 A=8F => DAA => 6809:A=F5  6309:A=15
C=1 H=0 A=90 => DAA => 6809:A=F0  6309:A=00
C=1 H=0 A=91 => DAA => 6809:A=F1  6309:A=01
C=1 H=0 A=92 => DAA => 6809:A=F2  6309:A=02
C=1 H=0 A=93 => DAA => 6809:A=F3  6309:A=03
C=1 H=0 A=94 => DAA => 6809:A=F4  6309:A=04
C=1 H=0 A=95 => DAA => 6809:A=F5  6309:A=05
C=1 H=0 A=96 => DAA => 6809:A=F6  6309:A=06
C=1 H=0 A=97 => DAA => 6809:A=F7  6309:A=07
C=1 H=0 A=98 => DAA => 6809:A=F8  6309:A=00
C=1 H=0 A=99 => DAA => 6809:A=F9  6309:A=01

C=1 H=1 A=80 => DAA => 6809:A=E6  6309:A=06
C=1 H=1 A=81 => DAA => 6809:A=E7  6309:A=07
C=1 H=1 A=82 => DAA => 6809:A=E8  6309:A=08
C=1 H=1 A=83 => DAA => 6809:A=E9  6309:A=09
C=1 H=1 A=84 => DAA => 6809:A=EA  6309:A=0A
C=1 H=1 A=85 => DAA => 6809:A=EB  6309:A=0B
C=1 H=1 A=86 => DAA => 6809:A=EC  6309:A=0C
C=1 H=1 A=87 => DAA => 6809:A=ED  6309:A=0D
C=1 H=1 A=88 => DAA => 6809:A=EE  6309:A=0E
C=1 H=1 A=89 => DAA => 6809:A=EF  6309:A=0F
C=1 H=1 A=8A => DAA => 6809:A=F0  6309:A=10
C=1 H=1 A=8B => DAA => 6809:A=F1  6309:A=11
C=1 H=1 A=8C => DAA => 6809:A=F2  6309:A=12
C=1 H=1 A=8D => DAA => 6809:A=F3  6309:A=13
C=1 H=1 A=8E => DAA => 6809:A=F4  6309:A=14
C=1 H=1 A=8F => DAA => 6809:A=F5  6309:A=15
C=1 H=1 A=90 => DAA => 6809:A=F6  6309:A=06
C=1 H=1 A=91 => DAA => 6809:A=F7  6309:A=07
C=1 H=1 A=92 => DAA => 6809:A=F8  6309:A=08
C=1 H=1 A=93 => DAA => 6809:A=F9  6309:A=09
C=1 H=1 A=94 => DAA => 6809:A=FA  6309:A=0A
C=1 H=1 A=95 => DAA => 6809:A=FB  6309:A=0B
C=1 H=1 A=96 => DAA => 6809:A=FC  6309:A=0C
C=1 H=1 A=97 => DAA => 6809:A=FD  6309:A=0D
C=1 H=1 A=98 => DAA => 6809:A=FE  6309:A=00
C=1 H=1 A=99 => DAA => 6809:A=FF  6309:A=00
```
The 6309 behaviour is consistent in both emulation mode and in native mode. This is not strictly a bug, because these values are illegal inputs to DAA. This is because the largest legitimate value of ACCA with C=1 comes from the addition 0x99 + 0x99 + 1 = 0x33.

The following C code corrects the correction in these cases:
```
if (cpu6309 && C == 1 && ACCA >= 0x80 && ACCA <= 0x99) {
                              // 6809 correction  6309 correction
   if (ACCA == 0x99) {
      correction = 0x68 - H;  // 0x60/0x66   ->   0x68/0x67
   } else if (ACCA == 0x98) {
      correction = 0x68;      // 0x60/0x66   ->   0x68/0x68
   } else if (ACCA >= 0x90) {
      correction += 0x10;     // 0x60/0x66   ->   0x70/0x76
   } else {
      correction += 0x20;     // 0x60/0x66   ->   0x80/0x86
   }
}
```
The Motorola and Hitachi datasheets state the overflow flag (V) is cleared after DAA.

In practice the overflow flag is updated as follows:
```
V = (the C new value) XOR (the new bit 7 of ACCA)
```
This applies to the 6809, and to the 6309 in both emulation and native modes.

In all cases these behaviours have been validated against original devices, by writing test cases that carefully (sometimes exhaustively) exercised the instruction, then exposed the resultant state by pushing it onto the stack.

## LIC output

In 6309 emulation mode, LIC occurs on the last cycle of the instruction, as per the 6809.

In 6309 native mode, LIC occurs on the first cycle of the instruction, rather like the 6502 Sync output does.

As you can imagine, it gets confusing when switching between modes.

When changing from emulation mode to native mode, the LDMD #&01 instruction takes 5 cycles, and none of the five cycles are marked with LIC.

When changing from native mode to emulation mode, the LDMD #&00 instruction takes 5 cycles, and both the first and last cycle are marked with LIC.

## Half-Carry Flag

The Motorola and Hitachi datasheets state the half-carry flag (H) becomes undefined after the following operations:
- ASLA/ASLB/ASL
- ASRA/ASRB/ASR
- CMPA/CMPB
- NEGA/NEGB/NEG
- SBCA/SBCB
- SUBA/SUBB

(Footnote 8 says: Value of half-carry flag is undefined)

In practice, in all these cases the half-carry flag is unaffected by the operation.

This applies to the 6809, and to the 6309 in both emulation and native modes.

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
On the 6309 the correction factor differs from the 6809 when C=1 and ACCA is in the range 80..99:
```
C=1 H=0 A=80 => DAA => 6809:A=E0  6309:A=00
C=1 H=0 A=81 => DAA => 6809:A=E1  6309:A=01
C=1 H=0 A=82 => DAA => 6809:A=E2  6309:A=02
C=1 H=0 A=83 => DAA => 6809:A=E3  6309:A=03
C=1 H=0 A=84 => DAA => 6809:A=E4  6309:A=04
C=1 H=0 A=85 => DAA => 6809:A=E5  6309:A=05
C=1 H=0 A=86 => DAA => 6809:A=E6  6309:A=06
C=1 H=0 A=87 => DAA => 6809:A=E7  6309:A=07
C=1 H=0 A=88 => DAA => 6809:A=E8  6309:A=08
C=1 H=0 A=89 => DAA => 6809:A=E9  6309:A=09
C=1 H=0 A=8A => DAA => 6809:A=F0  6309:A=10
C=1 H=0 A=8B => DAA => 6809:A=F1  6309:A=11
C=1 H=0 A=8C => DAA => 6809:A=F2  6309:A=12
C=1 H=0 A=8D => DAA => 6809:A=F3  6309:A=13
C=1 H=0 A=8E => DAA => 6809:A=F4  6309:A=14
C=1 H=0 A=8F => DAA => 6809:A=F5  6309:A=15
C=1 H=0 A=90 => DAA => 6809:A=F0  6309:A=00
C=1 H=0 A=91 => DAA => 6809:A=F1  6309:A=01
C=1 H=0 A=92 => DAA => 6809:A=F2  6309:A=02
C=1 H=0 A=93 => DAA => 6809:A=F3  6309:A=03
C=1 H=0 A=94 => DAA => 6809:A=F4  6309:A=04
C=1 H=0 A=95 => DAA => 6809:A=F5  6309:A=05
C=1 H=0 A=96 => DAA => 6809:A=F6  6309:A=06
C=1 H=0 A=97 => DAA => 6809:A=F7  6309:A=07
C=1 H=0 A=98 => DAA => 6809:A=F8  6309:A=00
C=1 H=0 A=99 => DAA => 6809:A=F9  6309:A=01

C=1 H=1 A=80 => DAA => 6809:A=E6  6309:A=06
C=1 H=1 A=81 => DAA => 6809:A=E7  6309:A=07
C=1 H=1 A=82 => DAA => 6809:A=E8  6309:A=08
C=1 H=1 A=83 => DAA => 6809:A=E9  6309:A=09
C=1 H=1 A=84 => DAA => 6809:A=EA  6309:A=0A
C=1 H=1 A=85 => DAA => 6809:A=EB  6309:A=0B
C=1 H=1 A=86 => DAA => 6809:A=EC  6309:A=0C
C=1 H=1 A=87 => DAA => 6809:A=ED  6309:A=0D
C=1 H=1 A=88 => DAA => 6809:A=EE  6309:A=0E
C=1 H=1 A=89 => DAA => 6809:A=EF  6309:A=0F
C=1 H=1 A=8A => DAA => 6809:A=F0  6309:A=10
C=1 H=1 A=8B => DAA => 6809:A=F1  6309:A=11
C=1 H=1 A=8C => DAA => 6809:A=F2  6309:A=12
C=1 H=1 A=8D => DAA => 6809:A=F3  6309:A=13
C=1 H=1 A=8E => DAA => 6809:A=F4  6309:A=14
C=1 H=1 A=8F => DAA => 6809:A=F5  6309:A=15
C=1 H=1 A=90 => DAA => 6809:A=F6  6309:A=06
C=1 H=1 A=91 => DAA => 6809:A=F7  6309:A=07
C=1 H=1 A=92 => DAA => 6809:A=F8  6309:A=08
C=1 H=1 A=93 => DAA => 6809:A=F9  6309:A=09
C=1 H=1 A=94 => DAA => 6809:A=FA  6309:A=0A
C=1 H=1 A=95 => DAA => 6809:A=FB  6309:A=0B
C=1 H=1 A=96 => DAA => 6809:A=FC  6309:A=0C
C=1 H=1 A=97 => DAA => 6809:A=FD  6309:A=0D
C=1 H=1 A=98 => DAA => 6809:A=FE  6309:A=00
C=1 H=1 A=99 => DAA => 6809:A=FF  6309:A=00
```
The 6309 behaviour is consistent in both emulation mode and in native mode. This is not strictly a bug, because these values are illegal inputs to DAA. This is because the largest legitimate value of ACCA with C=1 comes from the addition 0x99 + 0x99 + 1 = 0x33.

The following C code corrects the correction in these cases:
```
if (cpu6309 && C == 1 && ACCA >= 0x80 && ACCA <= 0x99) {
                              // 6809 correction  6309 correction
   if (ACCA == 0x99) {
      correction = 0x68 - H;  // 0x60/0x66   ->   0x68/0x67
   } else if (ACCA == 0x98) {
      correction = 0x68;      // 0x60/0x66   ->   0x68/0x68
   } else if (ACCA >= 0x90) {
      correction += 0x10;     // 0x60/0x66   ->   0x70/0x76
   } else {
      correction += 0x20;     // 0x60/0x66   ->   0x80/0x86
   }
}
```
The Motorola and Hitachi datasheets state the overflow flag (V) is cleared after DAA.

In practice the overflow flag is updated as follows:
```
V = (the C new value) XOR (the new bit 7 of ACCA)
```
This applies to the 6809, and to the 6309 in both emulation and native modes.






