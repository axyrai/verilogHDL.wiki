Design a Processor using verilog utilizing the concept of pipelining.

Instruction Set Architecture= RISC

## What is RISC ?
* RISC stands for Reduced Instruction Set Computing. 
* It is a type of Instruction set architecture that uses fewer and simpler instructions.
* It is designed to perform simpler instructions such that it can operate at higher speed performing **_Millions of Instructions Per Second (MIPS)._**

The processor we will design is MIPS32.

## Overview of MIPS32
* MIPS32 is a 32 bit processor.
* It has 32 general purpose registers ranging from R0 to R31.
* R0 is a special register that is hard-wired to zero.
* R0 can be used as the target register for any instruction whose result is to be discarded.
* R0 can also be used as a source when a zero value is needed.
* MIPS32 has special purpose 32 bit program counter that points to the next instruction to be executed.
* MIPS32 does not have flag registers like some other architectures.
* MIPS32 has a very few addressing modes. They are register addressing mode, immediate addressing mode, base addressing mode and PC-relative addressing mode.
* Only LOAD and STORE instructions can access memory, other instructions can access only registers.

## Addressing modes
MIPS32 architecture has four addressing modes: register addressing mode, immediate addressing mode, base addressing mode, and PC-relative addressing mode

### Register Addressing Mode
* Register addressing is the simplest addressing mode.
* In this Addressing mode both the source and destination operands are registers.
* Due to both being registers the instructions are executed much faster compared to other addressing modes.
* The number of registers are limited as there are only 32 registers.
* Example ADD R1,R2,R3

_This instruction will add the contents of register R2 and R3 and store it in R3._

### Immediate Addressing Mode
* Immediate addressing mode is used when the operand is a constant value and no memory access is required.
* In immediate addressing mode the operand is a constant value that is included in the instruction itself.
* It is useful in loading constants to into register or while performing arithmetic operations on constants.
* The constant value is sign-extended to 32 bits and used as the operand.
* Example ADDI R1,R2,25

_This instruction will add the immediate value of 25 to the value in register R2 and store the result in register R1._

### Base Addressing Mode
* Base addressing mode in MIPS32 is used to obtain the effective address of the operand.
* This is done by adding the content of the base register with the address part of the instruction.
* The base addressing mode is used when the operand is located in memory, and the address of the operand is calculated by adding a constant value to the contents of a register.
* The base addressing mode is useful for accessing arrays and other data structures that are stored in memory.
* Example LW R2,124(R8)

_This instruction will load the value from memory at the address R8+128 and the stores it in register R2._

### PC Relative Addressing Mode
* PC relative addressing mode is a memory addressing mode used by computer processors where the address of an operand is calculated as the sum of a program counter (PC) value and an offset value.
* It is a way of specifying memory addresses relative to the current position of the program counter.
* Example BGT R2,R0,2000

_This instruction will branch to the instruction at memory address 2000 if the value at register R2 is greater than value at register R0_

processor name = MIPS32
Overview of MIPS32 processor

