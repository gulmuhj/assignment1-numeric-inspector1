Project overview:
The purpose of the program is to declare variables of different data types, store them memory, transfer them between memory and CPU registers, and perform arithmetic operations.

Environment and Program structure:
IDE: SASM
Assembler: NASM
Architecture: x86-64
Syntax: Intel(NASM)

Sections:
section data-stores initialized variables 
section bss-reserves memory for variables
section text -contains executable instructions(transfer, addition, substraction, multiplication, division)

The registers used to temporarily store values, memory stores variables and calculated results.

Data representation:
data types: db 1 byte(8bits), dw 2 bytes(16 bits), dd 4 bytes(32bits), dq 8 bytes(64 bits)

Implementation and results: 
MOV transfers data between registers and memory, MOVZX transfers a smaller unsigned value into a larger register and fills higher bits with zeros. Both are used in the program to transfer data.

The program also implements ADD, SUB,IMUL, DIV, signed addition operation. 

Results: 
| Operation | Expected | Actual |
| :--- | ---: | ---: |
| Addition (`ADD`) | 133 | 133 |
| Subtraction (`SUB`) | 117 | 117 |
| Multiplication (`IMUL`) | 1000 | 1000 |
| Division quotient (`DIV`) | 15 | 15 |
| Division remainder (`DIV`) | 5 | 5 |
| Signed addition (`ADD`) | -29 | -29 |

Instructions to assemble and run: 
Open SASM, select NASM as the assembler, select x86-64 architecture. Open assignment1_assembler_sourcecode.asm and execute the program. Check thr content of registers and memory values using the debugger.

Screenshots:

| Screenshot 1 | Screenshot 2 |
| --- | --- |
| [![Screenshot 1](docs/photo_1_2026-12-15_11-14-48.jpg)](docs/photo_1_2026-12-15_11-14-48.jpg) | [![Screenshot 2](docs/photo_2_2026-12-15_11-14-48.jpg)](docs/photo_2_2026-12-15_11-14-48.jpg) |
| **Screenshot 3** | **Screenshot 4** |
| [![Screenshot 3](docs/photo_3_2026-12-15_11-14-48.jpg)](docs/photo_3_2026-12-15_11-14-48.jpg) | [![Screenshot 4](docs/photo_4_2026-12-15_11-14-48.jpg)](docs/photo_4_2026-12-15_11-14-48.jpg) |
