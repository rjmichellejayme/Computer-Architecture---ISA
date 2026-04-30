# Computer Architecture — ISA Simulation

This project implements a simplified Instruction Set Architecture (ISA) in Python, designed to demonstrate core concepts of binary conversion, storage management, addressing modes, instruction encoding, and program execution.

## Features

### Binary Conversion (`convert.py`)
- Classes for handling precision, fractional binary conversions, and length formatting.
- Utilities for rounding decimals and padding values with zeros.
- Conversion between decimal, binary, and single/half precision formats.

### Storage System (`storage.py`)
- Simulated memory and register storage with load/store operations.
- Special storage for variables linked to memory and registers.
- Support for general-purpose registers (R1–R7), stack pointers, program counters, and array pointers.

### Addressing Modes (`addressing.py`)
- Implemented direct, indirect, indexed, register, and stack addressing modes.
- Utility class for streamlined access to memory and register data.

### Instruction Encoding (`compiler.py`)
- Conversion of high-level instructions into 32-bit binary instruction codes.
- Support for arithmetic, logical, stack, and control flow operations.
- Handling of conditional jumps and special instructions (DEF, DEB, etc.).

### Program Execution (`run.py`)
- Exception handling for runtime
