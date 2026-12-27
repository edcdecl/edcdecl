Hello 👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋.

See my [Codeberg repositories](https://codeberg.org/edcdecl?tab=repositories) or [GitHub repositories](https://github.com/edcdecl?tab=repositories).

## Project overviews

### Done

- [WaitingList](https://github.com/processor-soft/WaitingList): Restaurant waiting list app (**C#**)
- ScanningUtilities: Document scanning and filing tools for an auto finance office (**C#**)
- [LightSim](https://github.com/edcdecl/LightSim): Scientific simulation of light based on the idea of light as waves (**Rust**)
- [apcsa](https://codeberg.org/edcdecl/apcsa): Coursework for AP Computer Science A (**Java**)
- [GENSTACKSTRING](https://codeberg.org/edcdecl/GENSTACKSTRING): Generate assembly that pushes a null-terminated string onto the stack (**FASM**)
- [instr-dumper](https://codeberg.org/edcdecl/instr-dumper): Dump the instruction representation of various Rust x86 disassemblers (**Rust**)

### In-progress

- Coursework for classes at my school (**C++**)
  - I will probably open-source the libraries I wrote to facilitate assignment completion
- aphid: Modernized version of [rohitab's API Monitor](http://www.rohitab.com/apimonitor)

### Backburner

- [proplogtools](https://codeberg.org/edcdecl/proplogtools): Crates for constraint solving on propositional logic (**Rust**)
- Decompiler for MS-DOS binaries with overlays (**Rust**)
  - ~~Currently reverse engineering the overlay manager implementation and overlay format~~
- Distributed point-of-sale system (**Rust**)
  - Architected around deterministic simulation testing
  - To run on Windows Embedded POSReady 7 (x86-64), 2 GiB RAM max, with a 2 core CPU from 2010
- Minesweeper with an incremental solver for Windows 3.0, 3.1, and modern OSes (**C**, **Rust**)
- Expression matcher for finding strings (unicode / as a regex) in massive folders (**Rust**)
  - Supposed to be faster than ripgrep by building an index first

### Ideas

- Program to preprocess files before compression (e.g. decompressing compressed internal streams)
- FPC with LLVM codegen
  - Modify FPC so it emits something right before codegen, then something can turn that into LLVM IR with the LLVM API
  - Or, modify FPC so it emits text LLVM IR and give that to clang
  - Or a middle ground
- PE import table verifier
  - Inserts a stub that verifies imports are unchanged, or sidesteps changes by manually resolving imports
- x86 assembly linter, preprocessor, and verifier
- Document scanning library for Rust
  - Something like [cyanfish's NAPS2](https://github.com/cyanfish/naps2), but in Rust. TWAIN, WIA, SANE, eSCL, ICA, ISIS
- Decompressor for [PEtite](https://www.un4seen.com/petite/)
  - I made significant progress on reverse engineering PEtite's format in July 2025
