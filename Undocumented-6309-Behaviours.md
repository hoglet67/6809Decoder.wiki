## Contents

* [Introduction](#introduction)
* [References](#references)
* [Undocumented M Register](#undocumented-m-register)
* [Illegal Instruction Trap](#illegal-instruction-trap)
* [LIC Differences](#lic-differences)
* [Half-Carry Flag](#half-carry-flag)
* [DAA](#daa)
* [DIVD](#divd)
* [DIVQ](#divq)
* [LDQ](#ldq)
* [MULD](#muld)
* [SYNC](#sync)
* [TFM](#tfm)

## Introduction

This page attempts to clarify the behaviour of particular 6309 instructions where the existing documentation is either unclear, or is inconsistent. For example, when the overflow (V) or half-carry flag (H) become undefined after an instruction, what actually happens?

There is a similar page covering the 6809 [here](Undocumented-6809-Behaviours).

In all cases these behaviours have been validated against original devices, by writing test cases that carefully (sometimes exhaustively) exercised the instruction, then exposed the resultant state by pushing it onto the stack.

## References

The following 6309 references were used in the development of the 6809/6309 Bus Protocol decoder:
* [Hitachi 6309 datasheet](https://colorcomputerarchive.com/repo/Documents/Microprocessors/HD6309/Hitachi%20HD63x09E%20CMOS%20MPU%20(19xx)(Hitachi).pdf)
* [Motorola 6809 and Hitachi 6309 Programmer's Reference, by Darren Atkinson](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf)
* [The 6309 Book, by Chris Burke](https://colorcomputerarchive.com/repo/Documents/Books/The%206309%20Book%20(Burke%20&%20Burke).pdf)
* [Indexed Addressing Mode Post Bytes, an addendum to the book](https://colorcomputerarchive.com/repo/Documents/Microprocessors/HD6309/6309%20Indexed%20Cycle%20Counts.pdf)
* [HD63B09EP Technical Reference Guide, by Chet Simpson](https://colorcomputerarchive.com/repo/Documents/Microprocessors/HD6309/HD63B09EP%20Technical%20Reference%20Guide.pdf)
* [comp.sys.m6809 usenet archive](https://groups.google.com/g/comp.sys.m6809)

## Undocumented M Register

The 6309 contains an undocumented 8-bit working register that we are calling the M register, because one of the uses of this is to hold the value written back to memory in read-modify-write instructions.

This register can be read by the following code sequence:
```
LDX #0
ADDR DP, X
```
Bits 7..0 of X now contain bits 7..0 of M.

The following instructions modify M:
- Read-Modify-Write instructions (apart from AIM/EIM/OIM) - M takes the value of the result (written back to memory)
- AIM/EIM/OIM/TIM - M takes the value of the 8-bit immediate constant
- MUL - M takes the value of the B accumulator before the multiple
- MULD - M takes the sign of the result (0x00 if positive, 0xFF if negative)
- DIVD/DIVQ - M takes the sign of the quotient (0x00 if positive, 0xFF if negative)
- BITMD - M takes the value of the 8-bit immediate constant
- TFM - M is set to 0x00 (not sure about the exception cases, or when interrupted)

These cases were found with random testing and may not be exhaustive.

## Illegal Instruction Trap

The following things generate an illegal instruction trap (through vector 0xFFF0)
* All undefined opcodes (of which there are 330)
* The following undefined index postbytes (0x92, 0xB2, 0xBF, 0xD2, 0xDF, 0xF2, 0xFF)
* TFM with an illegal source or destination register (only D, X, Y, U, S are legal)

The following things do not generate an illegal instruction trap:
* The directbit addressing mode with the register bits=11 (this appears to select the zero register)
* Writing back to the zero register with EXN, TFR or a directbit instruction (no write occurs)

## LIC Differences

In 6309 emulation mode, LIC occurs on the last cycle of the instruction, as per the 6809.

In 6309 native mode, LIC occurs on the first cycle of the instruction, rather like the 6502 Sync output does.

As you can imagine, it gets confusing when switching between modes.

When changing from emulation mode to native mode, the LDMD #&01 instruction takes 5 cycles, and none of the five cycles are marked with LIC.

When changing from native mode to emulation mode, the LDMD #&00 instruction takes 5 cycles, and both the first and last cycle are marked with LIC.

## Half-Carry Flag

The Hitachi datasheet states the half-carry flag (H) becomes undefined after the following operations:
- ASLA/ASLB/ASL
- ASRA/ASRB/ASR
- CMPA/CMPB
- NEGA/NEGB/NEG
- SBCA/SBCB
- SUBA/SUBB

(Footnote 8 says: Value of half-carry flag is undefined)

In practice, in all these cases the half-carry flag is unaffected by the operation.

This applies in both emulation and native modes.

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
The Hitachi datasheet states the overflow flag (V) is cleared after DAA.

In practice the overflow flag is updated as follows:
```
V = (the C new value) XOR (the new bit 7 of ACCA)
```
This applies in both emulation and native modes.

## DIVD

The cycle count of DIVD is more complex that has previously been documented:

Start with the base value for the addressing mode, for example for direct addressing mode:
```
DIVD <direct> (in native mode) = 26 cycles
DIVD <direct> (in emulation mode mode) = 27 cycles
```
If a division by zero occurs, the division is aborted and the current machine state is pushed to the stack. In emulation mode subtract 2 cycles. In native mode the base cycle count will be correct. No further corrections are needed.

If the dividend is negative, then add one cycle.

If the divisor is negative, then add one cycle.

If range-overflow occurs (the magnitude of the quotient exceeds 255) then subtract 13 cycles.

If twos-complement overflow occurs (magnitude of the quotient is 128..255) then subtract 1 cycle.

After a division by zero:
```
ACCA = unchanged
ACCB = unchanged
Z = 1
N = 0
V = 0
C = unchanged
```
After a range overflow:
```
ACCA, ACCB = 16-bit magnitude of the dividend
Z = 0
N = sign of the dividend
V = 1
C = 0
```
After a two's complement overflow:
```
ACCA = 8-bit two-complement remainer (which will be correct and will have the sign of the dividend)
ACCB = 8-bit magnitude of the quotient (which will be 128..255)
Z = 0
N = 0
V = 1
C = bit 0 of the magnitude of the quotient
```

## DIVQ

The cycle count of DIVQ is more complex that has previously been documented:

Start with the base value for the addressing mode, for example for direct addressing mode:
```
DIVQ <direct> (in native mode) = 35 cycles
DIVQ <direct> (in emulation mode mode) = 36 cycles
```
If a division by zero occurs, the division is aborted and the current machine state is pushed to the stack. In emulation mode subtract 10 cycles. In native mode subtract 8 cyckes. No further corrections are needed.

If the dividend is negative, then add one cycle.

If the divisor is negative, then add one cycle.

If range-overflow occurs (the magnitude of the quotient exceeds 65535) then subtract 21 cycles.

If twos-complement overflow occurs (magnitude of the quotient is 32768..65536) no further correction is required.

After a division by zero:
```
ACCA = unchanged
ACCB = unchanged
ACCE = unchanged
ACCF = unchanged
Z = 1
N = 0
V = 0
C = unchanged
```
After a range overflow:
```
ACCA, ACCB, ACCE, ACCF = 32-bit magnitude of the dividend
Z = 0
N = sign of the dividend
V = 1
C = 0
```
After a two's complement overflow:
```
ACCA,ACCB = 16-bit two-complement remainer (which will be correct and will have the sign of the dividend)
ACCE,ACCF = 16-bit magnitude of the quotient (which will be 32768..65535)
Z = 0
N = 0
V = 1
C = bit 0 of the magnitude of the quotient
```
## LDQ

Some documentation (e.g. Atkinson page 94) states that V is cleared by LDQ. This does not appear to be the case; V is unchanged by LDQ.

There is also a bug in LDQ where the Z flag is set based only on bits 31..16 of the result in Q (i.e. the part in A/B)

## MULD

The cycle count of MULD is more complex that has previously been documented:

Start with the base value for the addressing mode, for example for direct addressing mode:
```
MULD <direct> (in native mode) = 29 cycles
MULD <direct> (in emulation mode mode) = 30 cycles
```
If either or both of the operands are negative, add two cycles.

This behaviour suggests that internally the multiple is implemented using unsigned arithemetic.

There is also a bug in MULD where the Z flag is set based only on bits 31..16 of the result in Q (i.e. the part in A/B)

## SYNC

There appears to be a bug with SYNC in native mode. If the preceeding instruction executes in a single cycle, then it seems any flag changes are not reliably saved.

The clearest example was:
```
7E08 : B9 AC F2       : ADCA  $ACF2          :     4 : A=51 N=0 Z=0 V=0 C=1
7E0B : 4F             : CLRA                 :     1 : A=00 N=0 Z=1 V=0 C=0
7E0C : 13             : SYNC                 : 11413 : A=00 N=0 Z=1 V=0 C=0
7E0D :                : INTERRUPT !!         :    22 : A=00 N=0 Z=0 V=0 C=1 : Prediction failed for: Z,C
```
The flags pushed by the interrupt included:
```
N=0 Z=0 V=0 C=1 : Prediction failed for: Z,C
```
CLRA sets N=0 Z=1 V=0 C=0, so something has gone wrong here.

This only happens in native mode; in emulated mode the instruction takes 2-cycles and the flags are always correct.

Here are some example traces from the 6809 Decoder of this an other similar failures:
```
7E14 : F7 86 82       : STB   $8682          :   4 : A=00 B=BF E=C9 F=C0 X=C9D0 Y=DF56 U=C0E7 S=0205 DP=CA T=4567 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E17 : 57             : ASRB                 :   1 : A=00 B=DF E=C9 F=C0 X=C9D0 Y=DF56 U=C0E7 S=0205 DP=CA T=4567 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E18 : 13             : SYNC                 :32633 : A=00 B=DF E=C9 F=C0 X=C9D0 Y=DF56 U=C0E7 S=0205 DP=CA T=4567 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E19 :                : INTERRUPT !!         :  22 : A=00 B=DF E=C9 F=C0 X=C9D0 Y=DF56 U=C0E7 S=01F7 DP=CA T=4567 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: N
--
7E76 : A1 CC 34       : CMPA  $34,PCR        :   5 : A=54 B=6B E=E0 F=F3 X=0000 Y=0000 U=4CC7 S=0200 DP=6A T=0000 E=0 F=0 H=0 I=0 N=1 Z=0 V=1 C=1 DZ=0 IL=1 FM=0 NM=1
7E79 : 47             : ASRA                 :   1 : A=2A B=6B E=E0 F=F3 X=0000 Y=0000 U=4CC7 S=0200 DP=6A T=0000 E=0 F=0 H=0 I=0 N=0 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E7A : 13             : SYNC                 :32120 : A=2A B=6B E=E0 F=F3 X=0000 Y=0000 U=4CC7 S=0200 DP=6A T=0000 E=0 F=0 H=0 I=0 N=0 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E7B :                : INTERRUPT !!         :  22 : A=2A B=6B E=E0 F=F3 X=0000 Y=0000 U=4CC7 S=01F2 DP=6A T=0000 E=1 F=1 H=0 I=1 N=0 Z=0 V=1 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: C
--
7E2B : EC 69          : LDD   $09,S          :   6 : A=F4 B=0A E=95 F=72 X=7E80 Y=3496 U=7DFE S=0200 DP=00 T=7CFF E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E2D : 44             : LSRA                 :   1 : A=7A B=0A E=95 F=72 X=7E80 Y=3496 U=7DFE S=0200 DP=00 T=7CFF E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E2E : 13             : SYNC                 :32457 : A=7A B=0A E=95 F=72 X=7E80 Y=3496 U=7DFE S=0200 DP=00 T=7CFF E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E2F :                : INTERRUPT !!         :  22 : A=7A B=0A E=95 F=72 X=7E80 Y=3496 U=7DFE S=01F2 DP=00 T=7CFF E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: C
--
7E03 : E7 C3          : STB   ,--U           :   6 : A=0E B=00 E=00 F=00 X=7E80 Y=0000 U=FFFE S=0200 DP=00 T=0209 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E05 : 1D             : SEX                  :   1 : A=00 B=00 E=00 F=00 X=7E80 Y=0000 U=FFFE S=0200 DP=00 T=0209 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E06 : 13             : SYNC                 :32662 : A=00 B=00 E=00 F=00 X=7E80 Y=0000 U=FFFE S=0200 DP=00 T=0209 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E07 :                : INTERRUPT !!         :  22 : A=00 B=00 E=00 F=00 X=7E80 Y=0000 U=FFFE S=01F2 DP=00 T=0209 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: Z
--
7E22 : 91 44          : CMPA  $44            :   3 : A=00 B=B9 E=A6 F=84 X=7E80 Y=8481 U=3A2B S=0200 DP=8B T=0000 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E24 : 4D             : TSTA                 :   1 : A=00 B=B9 E=A6 F=84 X=7E80 Y=8481 U=3A2B S=0200 DP=8B T=0000 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E25 : 13             : SYNC                 :32475 : A=00 B=B9 E=A6 F=84 X=7E80 Y=8481 U=3A2B S=0200 DP=8B T=0000 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E26 :                : INTERRUPT !!         :  22 : A=00 B=B9 E=A6 F=84 X=7E80 Y=8481 U=3A2B S=01F2 DP=8B T=0000 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: Z
--
7E0E : A5 FC 13       : BITA  [$13,PCR]      :   8 : A=C0 B=77 E=C0 F=D8 X=7E80 Y=DC81 U=10FC S=0200 DP=00 T=DC81 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E11 : 58             : ASLB                 :   1 : A=C0 B=EE E=C0 F=D8 X=7E80 Y=DC81 U=10FC S=0200 DP=00 T=DC81 E=1 F=1 H=0 I=1 N=1 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E12 : 13             : SYNC                 :32593 : A=C0 B=EE E=C0 F=D8 X=7E80 Y=DC81 U=10FC S=0200 DP=00 T=DC81 E=1 F=1 H=0 I=1 N=1 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E13 :                : INTERRUPT !!         :  22 : A=C0 B=EE E=C0 F=D8 X=7E80 Y=DC81 U=10FC S=01F2 DP=00 T=DC81 E=1 F=1 H=0 I=1 N=0 Z=0 V=1 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: N,C
--
7E08 : 74 8A 92       : LSR   $8A92          :   6 : A=ED B=FF E=00 F=00 X=7E80 Y=A97C U=0000 S=0200 DP=D8 T=01FE E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E0B : 5A             : DECB                 :   1 : A=ED B=FE E=00 F=00 X=7E80 Y=A97C U=0000 S=0200 DP=D8 T=01FE E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E0C : 13             : SYNC                 :32659 : A=ED B=FE E=00 F=00 X=7E80 Y=A97C U=0000 S=0200 DP=D8 T=01FE E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E0D :                : INTERRUPT !!         :  22 : A=ED B=FE E=00 F=00 X=7E80 Y=A97C U=0000 S=01F2 DP=D8 T=01FE E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: N
--
C0C7 : 3B             : RTI                  :  17 : A=A9 B=C0 E=FF F=FE X=7E7E Y=9115 U=0000 S=01F9 DP=13 T=0000 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E7A : 56             : RORB                 :   1 : A=A9 B=60 E=FF F=FE X=7E7E Y=9115 U=0000 S=01F9 DP=13 T=0000 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E7B : 13             : SYNC                 :16437 : A=A9 B=60 E=FF F=FE X=7E7E Y=9115 U=0000 S=01F9 DP=13 T=0000 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E7C :                : INTERRUPT !!         :  22 : A=A9 B=60 E=FF F=FE X=7E7E Y=9115 U=0000 S=01EB DP=13 T=0000 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: C
--
7E3A : A0 AC 37       : SUBA  $37,PCR        :   5 : A=4A B=CD E=F5 F=0C X=7F5A Y=7DFD U=D07B S=0200 DP=62 T=0228 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E3D : 49             : ROLA                 :   1 : A=95 B=CD E=F5 F=0C X=7F5A Y=7DFD U=D07B S=0200 DP=62 T=0228 E=1 F=1 H=0 I=1 N=1 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E3E : 13             : SYNC                 :32403 : A=95 B=CD E=F5 F=0C X=7F5A Y=7DFD U=D07B S=0200 DP=62 T=0228 E=1 F=1 H=0 I=1 N=1 Z=0 V=1 C=0 DZ=0 IL=1 FM=0 NM=1
7E3F :                : INTERRUPT !!         :  22 : A=95 B=CD E=F5 F=0C X=7F5A Y=7DFD U=D07B S=01F2 DP=62 T=0228 E=1 F=1 H=0 I=1 N=1 Z=0 V=1 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: C
--
C0C7 : 3B             : RTI                  :  17 : A=7C B=14 E=C9 F=C0 X=7E80 Y=C0D8 U=2469 S=0200 DP=F4 T=0909 E=1 F=1 H=0 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E04 : 57             : ASRB                 :   1 : A=7C B=0A E=C9 F=C0 X=7E80 Y=C0D8 U=2469 S=0200 DP=F4 T=0909 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E05 : 13             : SYNC                 :32625 : A=7C B=0A E=C9 F=C0 X=7E80 Y=C0D8 U=2469 S=0200 DP=F4 T=0909 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E06 :                : INTERRUPT !!         :  22 : A=7C B=0A E=C9 F=C0 X=7E80 Y=C0D8 U=2469 S=01F2 DP=F4 T=0909 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: C
--
7E08 : B9 AC F2       : ADCA  $ACF2          :   4 : A=51 B=6B E=76 F=5D X=7E80 Y=0002 U=FF80 S=0200 DP=CA T=FF80 E=1 F=1 H=1 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E0B : 4F             : CLRA                 :   1 : A=00 B=6B E=76 F=5D X=7E80 Y=0002 U=FF80 S=0200 DP=CA T=FF80 E=1 F=1 H=1 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E0C : 13             : SYNC                 :11413 : A=00 B=6B E=76 F=5D X=7E80 Y=0002 U=FF80 S=0200 DP=CA T=FF80 E=1 F=1 H=1 I=1 N=0 Z=1 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E0D :                : INTERRUPT !!         :  22 : A=00 B=6B E=76 F=5D X=7E80 Y=0002 U=FF80 S=01F2 DP=CA T=FF80 E=1 F=1 H=1 I=1 N=0 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: Z,C
--
7E02 : BB F4 E2       : ADDA  $F4E2          :   4 : A=A8 B=7B E=75 F=50 X=7E80 Y=01FF U=012D S=0200 DP=35 T=D7D7 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1
7E05 : 53             : COMB                 :   1 : A=A8 B=84 E=75 F=50 X=7E80 Y=01FF U=012D S=0200 DP=35 T=D7D7 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E06 : 13             : SYNC                 :32672 : A=A8 B=84 E=75 F=50 X=7E80 Y=01FF U=012D S=0200 DP=35 T=D7D7 E=1 F=1 H=0 I=1 N=1 Z=0 V=0 C=1 DZ=0 IL=1 FM=0 NM=1
7E07 :                : INTERRUPT !!         :  22 : A=A8 B=84 E=75 F=50 X=7E80 Y=01FF U=012D S=01F2 DP=35 T=D7D7 E=1 F=1 H=0 I=1 N=0 Z=0 V=0 C=0 DZ=0 IL=1 FM=0 NM=1 : Prediction failed for: N,C
```
All occur on single-cycle instructions; I have never seen a multi-cycle instruction fail in this way.

## TFM

The TFM instruction can be interrupted, and will be restarted after the RTI returns control to it.

The interruption happens after the [R0] read, but before the [R1] write. When restarted, the [R0] read happens a second time. This means that TFM cannot safely be used to read blocks of data from a I/O register, but can be safely used to write block of data to a I/O register.

TFM with an illegal source or destination register (only D, X, Y, U, S are legal) genrates an illegal instruction trap.

If TFM completes normally, then Z is set.

If TFM completes abnormally (because it is interrupted or it generates an illegal instruction trap), then Z is cleared.

TFM can be used with the source and destination register being the same register, so any emulation should handle this case. For example:
```
LDW  #$100
LDX  #$2000
TFM  X+,X+
```
This will read $2000, write $2001, read $2002, write $2003, ..., read $21fe, write $21ff.

On exit, W will be zero, and X will be $2200.
