# Harmony Search Language (HS-L)

**HS-L** is a lightweight interpreter-based solver  
designed to define and solve mathematical optimization problems  
through a simple problem-definition script powered by the **Harmony Search** algorithm.

It allows users to describe objectives, variables, and constraints in an intuitive DSL,  
and automatically finds the optimal solution without writing C++ code.

---

## Concept Overview

HS-L bridges *problem definition* and *metaheuristic optimization* in a single workflow.

![flowchart-hsl](https://github.com/user-attachments/assets/2a89acdb-2bd8-4c58-b0bf-1673756f270c)


> **`.hs` file** → defines the optimization model (objective, variables, constraints)  
> **`.hsparm` file** → provides Harmony Search configuration (HMS, HMCR, PAR, MaxImp, etc.)

---

## Example

### Problem Definition (`input.hs`)
```hsl
[OBJ] max 10 * x + 4 * y
[VAR] x, 0, 10, int
[VAR] y, 0, 10, any
[ST] 10 * x + 5 * y <= 300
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
./hsl -i input.hs -p parameter.hsparm
```

Expected output:
```
Best value: -0.201976
x1 = 0.786037
x2 = 0.619003
Elapsed CPU time: 0.052 s
```

---

## Quick Build

HS-L is written in **C++20** and built using **CMake**.

```bash
cmake -B build -S .
cmake --build build --config Release
```

Binaries will be created under `/bin`:
- `hsl.exe` (Windows)
- `hsl-linux`
- `hsl-macos`

---

## License & Credits

Licensed under the **BSD 3-Clause License**.  
Uses **CLI11** for command-line interface parsing.

Acknowledgement:  
This project is based on the algorithmic design proposed by **Prof. Zong Woo Geem**,  
the original creator of the **Harmony Search** algorithm.

> Z. W. Geem, J. H. Kim, and G. V. Loganathan,  
> *“A New Heuristic Optimization Algorithm: Harmony Search,”*  
> SIMULATION, vol. 76, no. 2, pp. 60–68, 2001.

