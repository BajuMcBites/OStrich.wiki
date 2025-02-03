# TCR_EL1 Register Value

TCR Value: ```0x850102010```

Binary:
```
val: 00000000 00000000 00000000 00001000 01010000 00010000 00100000 00010000
         ^60        ^50         ^40        ^30       ^20        ^10        ^0
```

## Upper Address Space (TTBR1_EL1)
TG1 (Granule Size): [31:30] = 0b10
* Granule size for TTBR1_EL1 set to 4 KB.

T1SZ (Region Size Offset): [21:16] = 0b010000 -> 16
* Controls size of the memory region addressed by TTBR1_EL1.
* Region size = 2^(64 - T1SZ) = 2^48 bytes (256 TB).

SH1 (Shareability Attribute): [29:28] = 0b10
* Memory is Outer Shareable.
* Chosen over Inner Shareable for stricter sharing constraints.

ORGN1 (Outer Cacheability): [27:26] = 0b00
* Non-cacheable for outer memory accesses.

IRGN1 (Inner Cacheability): [25:24] = 0b00
* Non-cacheable for inner memory accesses.

EPD1 (Translation Table Walk Disable): [23] = 0b0
* Translation walks enabled for addresses using TTBR1_EL1.

## Upper Address Space (TTBR0_EL1)
T0SZ (Region Size Offset): [5:0] = 0b010000 -> 16
* Region size = 2^(64 - T0SZ) = 2^48 bytes (256 TB).

EPD0 (Translation Table Walk Disable): [7] = 0b0
* Translation walks enabled for addresses using TTBR0_EL1.

IRGN0 (Inner Cacheability): [9:8] = 0b00
* Non-cacheable for inner memory accesses.

ORGN0 (Outer Cacheability): [11:10] = 0b00
* Non-cacheable for outer memory accesses.

SH0 (Shareability Attribute): [13:12] = 0b10
* Memory is Outer Shareable.

TG0 (Granule Size): [15:14] = 0b00
* Granule size for TTBR0_EL1 set to 4 KB.

## Context Switch & Address Space Settings
A1 (ASID Selection): [22] = 0b0
* Uses TTBR0_EL1 ASID during context switches.

AS (Address Space): [36] = 0b1
* 16-bit ASID enabled for TLB allocation and matching.

## Physical Address Size & Top Byte Ignoring
IPS (Intermediate Physical Address Size): [34:32] = 0b000
* Set for 4 GB physical address space (smallest size).

TBI0 (Top Byte Ignore for TTBR0_EL1): [37] = 0b0
* Top byte not ignored (no metadata usage).

TBI1 (Top Byte Ignore for TTBR1_EL1): [38] = 0b0
* Top byte not ignored.

## Hardware Access/Dirty Bit Handling
HA (Hardware Access Flag Enable): [39] = 0b0
* Software-managed access flags.

HD (Hardware Dirty Bit Management): [40] = 0b0
* Software-managed dirty bit handling.

Assumptions
* DS (Differentiated Service): Assumed to be 0.

Remaining unused bits are set to 0.

# MAIR_EL1 Register Value

MAIR Value: ```0x0400440000000000```

Binary:
```
val: 00000100 00000000 01000100 00000000 00000000 00000000 00000000 00000000
```

Each byte describes a different set of attributes, low byte is 0, high byte is 7.

For device memory:
0b0000dd00

For normal memory:
0bxxxxiiii

where xxxx != 0 and iiii != 0

x's refer to outer memory
i's refer to inner memory

## Attr Index 7 (UART / all device pages for now)
0x04 -- 0b00000100
*non guarded and non reordering so good for printf (according to chatgpt)

## Attr Index 5 (Kernel Pages)
0x44 -- 0b01000100
* inner and outer non-cacheable









