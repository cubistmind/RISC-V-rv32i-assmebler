# RISC-V RV32I Assembler

A command-line assembler written in C that converts 37 RV32I base
integer instructions into 32-bit hexadecimal machine code. It is
designed for an educational RISC-V processor and Verilog SoC workflow.

> **ISA scope:** This assembler supports the 37 arithmetic, logical,
> shift, load, store, branch, upper-immediate, and jump instructions
> listed below. It does not currently implement `FENCE`, `ECALL`, or
> `EBREAK`. It also does not support labels or pseudo-instructions.


# Download the beta build application down here
>**Download:** [RV32I Assembler v1.0](https://github.com/cubistmind/RISC-V-rv32i-assmebler/releases/tag/v0.1.0)


https://github.com/user-attachments/assets/a8747456-cc2c-4055-81f2-a83fb6038c39



## Features

-   Interactive assembly input through Windows PowerShell or Command
    Prompt.
-   Saves entered source code to `program.asm`.
-   Encodes supported instructions into 32-bit machine code.
-   Generates `instructions.hex` for Verilog instruction memory.
-   Accepts decimal and hexadecimal immediate values.
-   Checks register names and instruction-specific immediate ranges.
-   Supports memory operands in `offset(xN)` form.
-   Implements all six standard instruction formats: R, I, S, B, U, and
    J.
-   Can write the original assembly instruction as a `//` comment beside
    its machine code.

## Supported instructions: all 37 listed instructions

### R-type: register-register arithmetic and logic (10)

  Instruction   Operation
  ------------- ----------------------------
  `ADD`         Add
  `SUB`         Subtract
  `SLL`         Logical left shift
  `SLT`         Set if less than, signed
  `SLTU`        Set if less than, unsigned
  `XOR`         Bitwise exclusive OR
  `SRL`         Logical right shift
  `SRA`         Arithmetic right shift
  `OR`          Bitwise OR
  `AND`         Bitwise AND

### I-type: immediate arithmetic and logic (9)

  Instruction   Operation
  ------------- --------------------------------------
  `ADDI`        Add immediate
  `SLTI`        Set if less than immediate, signed
  `SLTIU`       Set if less than immediate, unsigned
  `XORI`        Bitwise exclusive OR with immediate
  `ORI`         Bitwise OR with immediate
  `ANDI`        Bitwise AND with immediate
  `SLLI`        Logical left shift immediate
  `SRLI`        Logical right shift immediate
  `SRAI`        Arithmetic right shift immediate

### Load (5)

  Instruction   Operation
  ------------- ------------------------------
  `LB`          Load byte, sign-extended
  `LH`          Load halfword, sign-extended
  `LW`          Load word
  `LBU`         Load byte, zero-extended
  `LHU`         Load halfword, zero-extended

### Store (3)

  Instruction   Operation
  ------------- ----------------
  `SB`          Store byte
  `SH`          Store halfword
  `SW`          Store word

### Branch (6)

  Instruction   Operation
  ------------- -------------------------------------------
  `BEQ`         Branch if equal
  `BNE`         Branch if not equal
  `BLT`         Branch if less than, signed
  `BGE`         Branch if greater than or equal, signed
  `BLTU`        Branch if less than, unsigned
  `BGEU`        Branch if greater than or equal, unsigned

### U-type: upper immediate (2)

  Instruction   Operation
  ------------- ---------------------------
  `LUI`         Load upper immediate
  `AUIPC`       Add upper immediate to PC

### Jump (2)

  Instruction   Operation
  ------------- ------------------------
  `JAL`         Jump and link
  `JALR`        Jump and link register

**Total: 10 + 9 + 5 + 3 + 6 + 2 + 2 = 37 instructions.**

## Requirements

-   GCC, such as MinGW-w64 GCC.
-   Windows PowerShell or Command Prompt.
-   Icarus Verilog or another Verilog simulator if using the generated
    output in a CPU simulation.

The current C source is Windows-oriented because it uses `windows.h` and
`_stricmp`.

## Build

Open PowerShell in the directory containing `assembler.c`:

``` powershell
gcc assembler.c -o assembler.exe
```

## Run

``` powershell
.\assembler.exe
```

Enter one instruction per line. Type `END` to finish.

Example:

``` asm
addi,x1,x0,10
addi,x2,x0,20
add,x3,x1,x2
slli,x4,x3,2
sw,x4,0(x0)
lw,x5,0(x0)
beq,x4,x5,8
jal,x0,8
END
```

The assembler saves the source in `program.asm` and generates
`instructions.hex`.

## Assembly syntax

The current parser uses comma-separated operands without spaces between
them.

### Registers

Registers are written as `x0` through `x31`.

``` asm
add,x3,x1,x2
```

### Immediate values

Decimal and hexadecimal immediate values are accepted. Use the `0x`
prefix for hexadecimal.

``` asm
addi,x1,x0,10
lui,x2,0x10000
```

### Memory operands

Use `offset(base_register)`:

``` asm
sw,x3,4(x1)
lw,x4,4(x1)
lb,x5,0(x1)
```

### Shift-immediate operands

For `SLLI`, `SRLI`, and `SRAI`, the shift amount must be from 0 through
31.

``` asm
slli,x3,x1,4
srli,x4,x2,2
srai,x5,x2,1
```

### Branch and jump offsets

The assembler accepts numeric byte offsets, not labels. Offsets must
satisfy the instruction's alignment and range requirements.

``` asm
beq,x1,x2,8
jal,x0,12
jalr,x1,0(x2)
```

Label definitions and automatic label resolution are not implemented.

## Generated files

  File                 Purpose
  -------------------- -------------------------------------
  `assembler.c`        C source code
  `assembler.exe`      Compiled Windows executable
  `program.asm`        Assembly source entered by the user
  `instructions.hex`   Generated hexadecimal machine code

Each successfully assembled instruction generates one 8-digit
hexadecimal word. When annotated output is enabled, the original
assembly instruction appears as a `//` comment.

Example:

``` text
00A00093 // addi,x1,x0,10
01400113 // addi,x2,x0,20
002081B3 // add,x3,x1,x2
```

## Connecting to a Verilog processor

Instruction memory can load the generated file with:

``` verilog
initial begin
    $readmemh("instructions.hex", RAM);
end
```

To run a newly assembled program:

1.  Run `assembler.exe` and enter the assembly program.
2.  Confirm that conversion succeeds.
3.  Ensure `instructions.hex` is in the simulator's current working
    directory.
4.  Start or restart the Verilog simulation so instruction memory loads
    the updated file.

`$readmemh` resolves the filename relative to the simulator's current
working directory.

## Scope and limitations

-   Supports the 37 instructions listed in this README.
-   Does not currently implement `FENCE`, `ECALL`, or `EBREAK`.
-   Does not support labels, symbolic branch/jump targets, or
    pseudo-instructions such as `NOP`, `LI`, `MV`, and `RET`.
-   Uses a simple comma-separated syntax.
-   The current source is Windows-oriented.
-   Generating a valid instruction word does not guarantee that a
    particular Verilog CPU can execute it. The processor's decoder, ALU,
    branch logic, load/store unit, and pipeline must also support the
    instruction.

## Workflow

``` text
Assembly entered in terminal
            |
            v
        program.asm
            |
            v
        C assembler
            |
            v
      instructions.hex
            |
            v
   Verilog instruction memory
            |
            v
      RV32I processor
```

## Future improvements

-   Add `FENCE`, `ECALL`, and `EBREAK`.
-   Add labels and automatic branch/jump offset calculation.
-   Improve error messages with source line numbers.
-   Support assembling an existing `.asm` file directly.
-   Add automated encoding tests for every supported instruction.
-   Add a one-command build and simulation workflow.

## LICENSE:


Copyright © 2026 [Manjurul Elahi Tanjil]

This project is licensed under the **Apache License 2.0**.

You are free to use, modify, distribute, and build upon this software, including for commercial purposes, subject to the terms and conditions of the license.

See the [LICENSE](LICENSE) file for the complete license text.

SPDX-License-Identifier: Apache-2.0

# This project demonstrates assembly parsing in C, RISC-V instruction
encoding, and generation of machine-code files for RISC-V RV32I 5-stage pipelined processor
implemented in Verilog.
