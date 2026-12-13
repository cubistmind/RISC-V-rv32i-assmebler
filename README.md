# RV32I C Assembler

A lightweight command-line assembler written in C that converts a
supported subset of RISC-V RV32I assembly instructions into 32-bit
hexadecimal machine code.

This project is intended for use with a Verilog-based RV32I
processor/SoC. Assembly is entered in the terminal, saved to
`program.asm`, translated by the C assembler, and written to
`instructions.hex` for loading into instruction memory.

> **Project status:** Educational assembler supporting a subset of
> RV32I. It is not yet a complete implementation of the RV32I
> specification.

## Features

-   Interactive assembly input through PowerShell or the Windows
    terminal.
-   Saves entered source instructions in `program.asm`.
-   Encodes supported instructions into 32-bit machine code.
-   Writes hexadecimal output to `instructions.hex`.
-   Accepts decimal and hexadecimal immediate values.
-   Checks register names and selected immediate ranges.
-   Supports memory operands in `offset(xN)` form.
-   Uses separate encoder functions for R-, I-, S-, B-, U-, and J-type
    formats.
-   Intended to work with Verilog instruction memory using `$readmemh`.

## Supported instructions

  Instruction   Format   Operation
  ------------- -------- -------------------------------------
  `ADD`         R-type   Adds two registers
  `SUB`         R-type   Subtracts one register from another
  `ADDI`        I-type   Adds an immediate value
  `LW`          I-type   Loads a 32-bit word from memory
  `SW`          S-type   Stores a 32-bit word to memory
  `BEQ`         B-type   Branches if two registers are equal
  `LUI`         U-type   Loads an upper immediate
  `JAL`         J-type   Jumps and writes a return address

The encoder functions implement six instruction formats: R, I, S, B, U,
and J. The parser currently recognizes only the eight instructions
listed above. Instructions such as `AND`, `OR`, `BNE`, and `ANDI` are
not yet supported in the current source.

## Requirements

-   GCC compiler, such as MinGW-w64 GCC.
-   Windows PowerShell or Command Prompt.
-   Icarus Verilog or another Verilog simulator if connecting the output
    to the CPU simulation.

The current source is Windows-oriented because it uses `windows.h` and
`_stricmp`.

## Build

Open PowerShell in the folder containing `assembler.c`:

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
sub,x4,x2,x1
sw,x3,0(x0)
lw,x5,0(x0)
beq,x3,x5,8
jal,x0,8
END
```

The program saves the assembly source in `program.asm` and generates
`instructions.hex`.

## Assembly syntax

Use comma-separated operands in the format shown. The current parser
expects the compact syntax without spaces between operands.

### Registers

Registers are written as `x0` through `x31`.

``` asm
add,x3,x1,x2
```

### Immediate values

Decimal and hexadecimal values are accepted. Use the `0x` prefix for
hexadecimal.

``` asm
addi,x1,x0,10
lui,x2,0x10000
```

### Memory operands

Use `offset(base_register)`:

``` asm
sw,x3,4(x1)
lw,x4,4(x1)
```

### Branch and jump offsets

The current parser accepts numeric offsets, not labels. Offsets are
expressed in bytes and must satisfy the alignment and range checks in
the assembler.

``` asm
beq,x1,x2,8
jal,x0,12
```

Label definitions and automatic label resolution are not implemented
yet.

## Generated files

  File                 Purpose
  -------------------- -------------------------------------
  `assembler.c`        Assembler source code
  `assembler.exe`      Compiled Windows program
  `program.asm`        Assembly source entered by the user
  `instructions.hex`   Generated machine-code words

Each successfully assembled instruction produces one 8-digit hexadecimal
word. If the annotated-output code is enabled and correctly configured,
the original assembly instruction can also appear as a `//` comment
beside its machine code.

Example of the intended annotated format:

``` text
00A00093 // addi,x1,x0,10
01400113 // addi,x2,x0,20
002081B3 // add,x3,x1,x2
```

## Connecting to the Verilog CPU

The instruction-memory module can load the generated file using:

``` verilog
initial begin
    $readmemh("instructions.hex", RAM);
end
```

To run a newly assembled program:

1.  Run `assembler.exe` and enter the assembly instructions.
2.  Check that the conversion completed successfully.
3.  Ensure `instructions.hex` is in the simulator's current working
    directory.
4.  Start or restart the Verilog simulation so instruction memory loads
    the new file.

The simulator's working directory matters because `$readmemh` resolves
the filename relative to that directory.

## Current limitations

-   Only the eight instructions listed in the supported-instructions
    table are recognized.
-   No labels or symbolic branch/jump targets.
-   Not a complete RV32I assembler.
-   Uses a simple comma-separated input syntax.
-   Windows-specific console and string-comparison functions are used.
-   The assembler generates machine code; execution and correctness also
    depend on the Verilog CPU implementation.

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
      RV32I CPU simulation
```

## Possible future improvements

-   Implement the remaining RV32I instructions.
-   Add labels and automatic branch/jump offset calculation.
-   Improve error messages with source line numbers.
-   Allow an existing `.asm` file to be assembled without interactive
    input.
-   Add automated tests for every instruction format.
-   Add a one-command build and simulation workflow.

## Project purpose

This assembler is part of an educational RV32I pipelined CPU/SoC
project. It demonstrates how assembly instructions are parsed in C, how
RISC-V instruction fields are encoded into machine code, and how
generated software instructions can be loaded into a processor
implemented in Verilog.
