# Assignment 1: Data and Arithmetic in x86-64 Assembly

A NASM program that declares values of different sizes, moves data between memory and CPU registers, and stores arithmetic results for inspection in the SASM debugger.

**Environment:** SASM · NASM · x86-64 · Intel syntax

## Program structure

| Section | Purpose |
| --- | --- |
| `.data` | Holds initialized variables. |
| `.bss` | Reserves space for variables and results. |
| `.text` | Contains the executable instructions. |

The program uses `db`, `dw`, `dd`, and `dq` to define values of 8, 16, 32, and 64 bits. `MOV` copies data between registers and memory. `MOVZX` copies a smaller unsigned value into a larger register and fills the upper bits with zeros.

## Results

| Operation | Expected | Actual |
| :--- | ---: | ---: |
| Addition (`ADD`) | 133 | 133 |
| Subtraction (`SUB`) | 117 | 117 |
| Multiplication (`IMUL`) | 1000 | 1000 |
| Division quotient (`DIV`) | 15 | 15 |
| Division remainder (`DIV`) | 5 | 5 |
| Signed addition (`ADD`) | -29 | -29 |

All six observed values match the expected results.

## Build and run

1. Open **SASM** and select **NASM** in **x64** mode.
2. Open [`src/assignment1_assembler_sourcecode.asm`](src/assignment1_assembler_sourcecode.asm).
3. Start a debugging session and step through the instructions. Inspect the registers and the values stored in memory, then compare them with the table above.

## Screenshots

Click any screenshot to open it at full size.

| Screenshot 1 | Screenshot 2 |
| --- | --- |
| [![Screenshot 1](docs/photo_1_2026-12-15_11-14-48.jpg)](docs/photo_1_2026-12-15_11-14-48.jpg) | [![Screenshot 2](docs/photo_2_2026-12-15_11-14-48.jpg)](docs/photo_2_2026-12-15_11-14-48.jpg) |
| **Screenshot 3** | **Screenshot 4** |
| [![Screenshot 3](docs/photo_3_2026-12-15_11-14-48.jpg)](docs/photo_3_2026-12-15_11-14-48.jpg) | [![Screenshot 4](docs/photo_4_2026-12-15_11-14-48.jpg)](docs/photo_4_2026-12-15_11-14-48.jpg) |
