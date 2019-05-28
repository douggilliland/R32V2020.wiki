= R32V2020 Instruction Set =

* All opcodes are 8-bits
* There are seven opcode classes
** The opcode class is encoded in the top three bits of the instruction
* The specific opcode within the class is the next five bits

== Opcode Classes ==

The opcode classes are:

* System
* ALU
* Immediate
* Load/Store
* Peripheral
* Stack
* Flow Control

=== System Opcodes ===

==== HCF - Halt and Catch Fire ====

* Causes the PC to stay at the current address
* Can only be cleared by a reset or power cycling of the target hardware

==== NOP - NO Operation ====

* Performs a no operation
* Does not change Condition Codes
* Does not change the Register File contents (other than advancing the PC)
* May end up being used prior to conditional branches as the pipelined is developed

==== RES - RESet the CPU ====

* Resets the program counter to zero
* Causes a pulse on the reset signal 
* Has the same effect as pressing the reset line

=== ALU Operations ===

==== ADS - ADd Store ====

* Add two registers and store in a third
* The three registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== MUL - MULtiply ====

* Multiplies two registers and store in a third
* The three registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== CMP - CoMPare ====

* Compares two registers but does not store the result
* The two registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== ORS - OR and Store ====

* Logical OR of two registers and store in a third
* The three registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== ARS - And Registers Store ====

* Logical AND of two registers and store in a third
* The three registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== XRS - eXclusive-or Register Store ====

* Logical Exclusive-OR of two registers and store in a third
* The three registers can be any register (even the same register)
* Sets the Condition Code Register bits

==== LS1 - Left Shift by 1 ====

* Shift register Left by 1 bit
* r1 has the count (r1=1) - May eventually implement other register choices via barrel shifter
* Sets the Condition Code Register bits

==== RS1 - Right Shift by 1 ====

* Shift register Right by 1 bit
* r1 has the count (r1=1) - May eventually implement other register choices via barrel shifter
* Sets the Condition Code Register bits

==== LR1 - Left Rotate by 1 ====

* Rotate register Left by 1 bit
* r1 has the count (r1=1) - May eventually implement other register choices via barrel shifter
* Sets the Condition Code Register bits

==== RR1 - Right Rotate by 1 ====

* Rotate register Right by 1 bit
* r1 has the count (r1=1) - May eventually implement other register choices via barrel shifter
* Sets the Condition Code Register bits

==== RA1 - Right Arithmetic shift by 1 ====

* Shift register Right by 1 bit
* Most significant bit is duplicated (allows for signed math)
* r1 has the count (r1=1) - May eventually implement other register choices via barrel shifter
* Sets the Condition Code Register bits

==== ENS - ENdian Swap ====

* Swaps the endian of a long register into a long register
** r[31..24] > r[7..0]
** r[23..16] > r[15..8]
** r[15..8] > r[23..16]
** r[7..0] > r[31..24]
* Useful for taking byte data packed into the Data RAM and re-ordering it to write it out to a peripheral

=== Immediate Operations  ===

==== LIL - Load Immediate Lower ====

* Takes the bottom 16-bits of the Instruction and puts it into the lower half of a register
** Does not affect the upper half of the register

==== LIU - Load Immediate Upper ====

* Takes the bottom 16-bits of the Instruction and puts it into the upper half of a register
** Does not affect the lower half of the register

=== Load/Store Operations ===

==== LDB - Load Data Byte ====

* Load register from a Data space
* Size is byte

==== x ====

