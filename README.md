Hello 👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋👋.

See my [repositories](https://codeberg.org/edcdecl?tab=repositories).

## Project overviews

### Done

- [Coursework for AP Computer Science A (**Java**)](https://codeberg.org/edcdecl/apcsa).
- [Dump the instruction representation of various Rust x86 disassemblers (**Rust**)](https://codeberg.org/edcdecl/instr-dumper).
- [Generate assembly that pushes a null-terminated string onto the stack (**FASM**)](https://codeberg.org/edcdecl/GENSTACKSTRING).

### In-progress

- [Coursework for classes at UCO (**C++**)](https://codeberg.org/edcdecl/uco).
- [Crates for constraint solving on propositional logic (**Rust**)](https://codeberg.org/edcdecl/proplogtools).

#### Decompiler for MS-DOS binaries with overlays (**Rust**)

**State**: Reverse engineering overlay manager architecture, implementation, and format.

#### Distributed point-of-sale system (**Rust**)

**Target platform**: Windows Embedded POSReady 7, 2 GiB RAM max, 2 core CPU from 2010.

**State**: Implementation.

### Ideas

- PE import table verifier: inserts a stub that verifies imports are unchanged, or silently ignores changes by manually resolving imports.
- x86(-64) assembly linter and preprocessor (very unlikely).
  - Stack coloring / stack packing to more efficiently allocate variables.
  - Notifies the user about potential optimizations (jump table, inline strcmp / strchr, algorithm fusion), controlled by directives.
- Modernized version of rohitab's API Monitor.
