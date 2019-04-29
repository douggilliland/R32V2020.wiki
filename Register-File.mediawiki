* 16 registers (r0-r15)
* All registers are 32-bits
* Some registers are dedicated and some registers are general purpose
* Almost all registers reset to zero at reset/power up

== General Purpose Registers ==

* r8-r15 are General Purpose registers

== Specialized Registers ==

* r0 - Always reads 0x0000
* r1 - Always reads 0x0001
* r2 - Always reads 0xffff
* r3 - Condition Code Register
* r4 - Stack Space Address Pointer
* r5 - Peripheral Space Address Pointer
* r6 - Data Space Address Pointer
* r7 - Instruction Space Address Pointer

=== r0 - Zero Value Register ===

* Read-only
* 0x0000 = value
* Set to 0x0000 at power up and reset

=== r1 - One Value Register ===

* Read-only
* 0x0001 = value
* Set to 0x0001 at power up and reset
* Useful for comparisons and two's complement math

=== r2 - All F's Register ===

* Read-only
* 0xFFFF = value
* Set to 0xFFFF at power up and reset
* Useful for two's complement math

=== r4 - Stack Space Address Pointer ===

* Readable from CPU
* Written at push/pulls

=== r5 - Peripheral Space Address Pointer ===

* Read/Write from CPU
* Reset to 0x0000 at power up and reset

* r6 - Data Space Address Pointer

* Read/Write from CPU
* Reset to 0x0000 at power up and reset
* Directly accesses BlockRAM attached to Data Address space address bits

* r7 - Instruction Space Address Pointer

* Read/Write from CPU
* Reset to 0x0000 at power up and reset
* Auto-increment after Instruction is read
* Directly accesses BlockRAM attached to Instruction Address space address bits
