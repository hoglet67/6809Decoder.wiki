## Half-Carry Flag

The Motorola datasheet says the half-carry flag (H) becomes undefined after the following operations:
- ASLA/ASLB/ASL
- ASRA/ASRB/ASR
- CMPA/CMPB
- NEGA/NEGB/NEG
- SBCA/SBCB
- SUBA/SUBB

(Footnote 8 says: Value of half-carry flag is undefined)

In practice, in all these cases the half-carry flag is unaffected by the operation

## DAA

The DAA operation preform the decimal adjust by adding a correction:
```
ACCA = ACCA + correction
```
On the 6809 the correction is calcuated as expected in all cases, see [Atkinson page 56](https://colorcomputerarchive.com/repo/Documents/Books/Motorola%206809%20and%20Hitachi%206309%20Programming%20Reference%20(Darren%20Atkinson).pdf#page=56) for details:
```
      int correction = 0x00;
      if (H == 1 || (ACCA & 0x0f) > 0x09) {
         correction |= 0x06;
      }
      if (C == 1 || (ACCA & 0xf0) > 0x90 || ((ACCA & 0xf0) > 0x80 && (ACCA & 0x0f) > 0x09)) {
         correction |= 0x60;
      }
```
On the 6309 the correction differs when C=1 and ACCA is in the range 80..99:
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
The 6309 behaviour is consistent in both emulation mode and in native mode. This is not strictly a bug, because these values represeny illegal inputs to DAA. This is because the largest legitimate value of ACCA with C=1 comes from the addition 0x99 + 0x99 + 1 = 0x33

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
The Motorola datasheets says the overflow flag (V) is cleared.

In practice the overflow flag is updated as follows:
```
V = (the C new value) XOR (the new bit 7 of ACCA)
```
## DIVD

The cycle count of DIVD is more complex that has previously been documented:

Start with the base value for the addressing mode, for example for direct addressing mode:
```
DIVD <direct> (in native mode) = 26 cycles
DIVD <direct> (in emulation mode mode) = 27 cycles
```
If a division by zero occurs, the calculation is aborted and the current machine state is pushed to the stack. In emulation mode subtract 2 cycles. In native mode the base cycle count will be correct. No further corrections are needed.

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
C = unchamged
```
After a range overflow:
```
ACCA, ACCB = magnitude of the dividend
Z = 0
N = sign of the dividend
V = 1
C = 0
```
After a two's complement overflow:
```
ACCA = remainer (which will be correct)
ACCB = magnitude of the quotient (which will be 128..255)
Z = 0
N = 0
V = 1
C = bit 0 of the magnitude of the quotient
```

## DIVQ

## Traps



