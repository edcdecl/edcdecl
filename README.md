Hello 👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋.

See my [repositories](https://codeberg.org/edcdecl?tab=repositories).

## Project overviews

### Done

- [Restaurant waiting list app (2022-12-17, **C#**)](https://github.com/processor-soft/WaitingList).
- Document scanning and filing tools for an auto finance office (2023-09-28, **C#**).
- [Scientific simulation of light based on the idea of light as waves (2024-04-06, **C++**)](https://github.com/edcdecl/LightSim).
- [Coursework for AP Computer Science A (2025-11-20, **Java**)](https://codeberg.org/edcdecl/apcsa).
- [Generate assembly that pushes a null-terminated string onto the stack (2025-05-09, **FASM**)](https://codeberg.org/edcdecl/GENSTACKSTRING).
- [Dump the instruction representation of various Rust x86 disassemblers (2025-11-29, **Rust**)](https://codeberg.org/edcdecl/instr-dumper).

### In-progress

- Coursework for classes at UCO (**C++**).
- Minesweeper with an increemntal solver for Windows 3.0 (**C**).

#### Decompiler for MS-DOS binaries with overlays (**Rust**)

**State**: Reverse engineering overlay manager architecture, implementation, and format.

#### Distributed point-of-sale system (**Rust**)

**Target platform**: Windows Embedded POSReady 7 (x86-64), 2 GiB RAM max, 2 core CPU from 2010.

**State**: Implementation.

### Backburner

- [Crates for constraint solving on propositional logic (**Rust**)](https://codeberg.org/edcdecl/proplogtools).

### Ideas, in order of likelihood

- FPC with LLVM codegen.
  - Modify FPC so it emits something right before codegen, then something can turn that into LLVM IR with the LLVM API.
  - Or, modify FPC so it emits text LLVM IR and give that to clang.
  - Or a middle ground.
- ~~Modernized version of [rohitab's API Monitor](http://www.rohitab.com/apimonitor).~~
  - I don't care about this right now.
- ~~PE import table verifier: inserts a stub that verifies imports are unchanged, or silently ignores changes by manually resolving imports.~~
  - I don't care about this right now.
- ~~x86 assembly linter and preprocessor.~~
  - ~~Stack coloring / stack packing to more efficiently allocate variables.~~
  - ~~Notifies the user about potential optimizations (jump table, inline strcmp / strchr, algorithm fusion), controlled by directives.~~
  - I don't care about this right now.
- ~~Document scanning library for Rust. Something like [cyanfish's NAPS2](https://github.com/cyanfish/naps2), but in Rust. TWAIN, WIA, SANE, eSCL, ICA, ISIS.~~
  - I don't care about this right now.
