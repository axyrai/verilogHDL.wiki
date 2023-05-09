There are 3 types of instructions in MIPS32.They are as follows.
1. R-Type (Register)
2. I-Type (Immediate)
3. J-Type (Jump)

## R-type Encoding
These type of instructions can have 3 register operands. There are 2 sources and a destination register. These are 32 bits long.

// add image

### **Opcode**
* Bits ranging 31 to 26 are the opcode.
* These are 6 bits long.
* It has 2^6= 64 possible variations for opcodes.
Some of the operations and their opcodes are given below.

| Opcode  | Operation |
| ------------- | ------------- |
| 000000  | ADD |
| 000001 | SUB |
| 000010 | AND |
| 000011 | OR |
| 000100 | SLT |
| 000101 | MUL |
| 111111 | HLT |

### **rs**
* Bits ranging from 25 to 21 are the source  register 1.
* These are 5 bit values.
* It can have 2^5=32 different values as there are 32 registers in MIPS32.

### **rt**
* Bits ranging from 20 to 16 are the source register 2.
* These are 5 bit values.
* It can have 2^5=32 different values as there are 32 registers in MIPS32.

### **rd**
* Bits ranging from 15 to 11 are the destination register.
* These are 5 bit values.
* It can have 2^5=32 different values as there are 32 registers in MIPS32.

### **shamt**
* shamt stands for shift amount.
* Bits ranging from 10 to 6 are the shift amount.
* There can be a maximum shift of 2^5=32 bits.

### **funct**
* Bits ranging from 5 to 0 is the Opcode extension.
* It is used in cases where there are different functions for the same opcode.


An example of R-Type Instruction is SUB R5,R12,R25
// add image

## I-type Encoding
These type of instructions can have 2 register operands and an immediate value. These instructions are 32 bits long.
// add img

### **Opcode**
* Bits ranging 31 to 26 are the opcode.
* These are 6 bits long.
* It has 2^6= 64 possible variations for opcodes.
Some of the operations and their opcodes are given below.

| Opcode  | Operation |
| ------------- | ------------- |
| 001000  | LW |
| 001001 | SW |
| 001010 | ADDI |
| 001011 | SUBI |
| 001100 | SLTI |
| 001101 | BNEQZ |
| 001110 | BEQZ |

### **rs**
* Bits ranging from 25 to 21 are the source  register.
* These are 5 bit values.
* It can have 2^5=32 different values as there are 32 registers in MIPS32.

### **rt**
* Bits ranging from 20 to 16 are the destination register.
* These are 5 bit values.
* It can have 2^5=32 different values as there are 32 registers in MIPS32.

### **Immediate data**
* Bits ranging from 15 to 0 are the constant or address.
* It is 16 bit data.
* Usually sign extending is used to make the address 16 bits.
* Sign extending is adding zeroes to the MSB.

// example 

## J-type Encoding
These type of instructions that are used for unconditional jumps.
// add img

### **Opcode**
* Bits ranging from 31 to 26 are the opcode.
* These are 6 bits long.
* It has 2^6= 64 possible variations for opcodes.
* There are 2 variation of jump instructions.
  * j ( jump to loop )
  * jal ( jump and link to loop )

### **Address**
* Bits ranging from 25 to 0 is the jump address.
* This is 26 bit long.
* It will store the address that is used along with the jump instruction.

//example
 

