There are 3 types of instructions in MIPS32.They are as follows.
1. R-Type (Register)
2. I-Type (Immediate)
3. J-Type (Jump)

## R-type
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