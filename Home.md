# Harmony Search Language (HS-L)

**HS-L** is a lightweight interpreter-based solver  
designed to define and solve mathematical optimization problems  
through a simple problem-definition script powered by the **Harmony Search** algorithm.

It allows users to describe objectives, variables, constants, aliases, and constraints in an intuitive DSL,  
and automatically finds the optimal solution without writing C++ code.

---

## Concept Overview

HS-L bridges *problem definition* and *metaheuristic optimization* in a single workflow.

![flowchart-hsl](https://github.com/user-attachments/assets/6eb7bcf2-03ea-4742-883c-3bafc5e31665)

> **`.hs` file** - defines the optimization model (objective, variables, constraints, aliases)  
> **`.hsparm` file** - provides Harmony Search configuration (HMS, HMCR, PAR, MaxImp, N_Seg)

---

## Example

### Problem Definition (`input.hs`)
```hsl
[OBJ] max 10 * x + 4 * y
[VAR] x, 0, 10, int
[VAR] y, 0, 10, any
[CONST] C1 = 100
[FUNC] fxy = 10 * x + 5 * y
[ST] 10 * x + 5 * y <= 300
[ST] fxy <= C1 * 3
[END]
```

### Parameters (`parameter.hsparm`)
```text
HMS,30
HMCR,0.95
PAR,0.7
MaxImp,30000
N_Seg,300
```

### Run
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs -p ./bin/parameter.hsparm
```

Expected output:
```
[INFO] Starting HS-L...
[HS-L] Run start | ...
Best value: ...
x[1] = ...
```

---

## Quick Build

HS-L is written in **C++20** and built using **CMake**.

```bash
cmake -B build -S .
cmake --build build --config Release
```

Pre-compiled binaries are bundled under `/bin`:
- `bin/Windows/hsl.exe`
- `bin/Windows/hsl_gui.exe`
- `bin/Linux/hsl`
- `bin/Linux/hsl_gui`
- `bin/macos/hsl`
- `bin/macos/hsl_gui.app`

Example files are also bundled under `/bin`:
- `bin/input.hs`
- `bin/parameter.hsparm`

---

## License & Credits

Licensed under the **BSD 3-Clause License**.  
Uses **CLI11** for command-line interface parsing and **wxWidgets** for the GUI.

Acknowledgement:  
This project is based on the algorithmic design proposed by **Prof. Zong Woo Geem**,  
the original creator of the **Harmony Search** algorithm.

> Z. W. Geem, J. H. Kim, and G. V. Loganathan,  
> *"A New Heuristic Optimization Algorithm: Harmony Search,"*  
> SIMULATION, vol. 76, no. 2, pp. 60-68, 2001.
