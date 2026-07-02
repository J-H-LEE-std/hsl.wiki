# Optimization Flow in HS-L

This document explains how HS-L defines, interprets, and solves optimization problems - from user scripts to the Harmony Search core.

---

## 1. Overview

HS-L bridges **mathematical optimization** and **metaheuristic search**. Therefore, HS-L works as *Optimization DSL* + *Harmony Search Engine*.
A user defines an optimization problem declaratively, and HS-L automatically interprets and solves it using the Harmony Search (HS) algorithm.

```
User Script (.hs) -> Lexer / Parser / AST -> Evaluator -> HSProblem -> Harmony Search Core -> Optimized Solution
```

---

## 2. Defining an Optimization Problem

An HS-L optimization model corresponds to the classical mathematical form:

$$ \begin{aligned}
&\text{maximize/minimize } f(x) \\
&\text{subject to constraints} \\
&x_k \in [l_k, u_k], \; x_k \in \mathbb{Z} \text{ or } \mathbb{R}
\end{aligned} $$

This structure is expressed through HS-L sections:

| Section | Purpose | Example |
|----------|----------|----------|
| `[OBJ]` | Objective function | `max 10 * x + 4 * y` |
| `[VAR]` | Variable declarations | `x, 0, 10, int` |
| `[CONST]` | Constant-like alias | `C1 = 100` |
| `[FUNC]` | Expression alias | `fxy = 10 * x + 5 * y` |
| `[ST]` | Constraints | `10 * x + 5 * y <= 300` |
| `[END]` | Terminates program | `---` |

**Example Script:**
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

---

## 3. Internal Interpretation

When executed, HS-L performs the following steps:

1. **Lexer** reads the text and produces tokens
2. **Parser** builds an **Abstract Syntax Tree (AST)**
3. **Evaluator** converts the AST into an internal `HSProblem` structure
4. **Runner** invokes the Harmony Search engine and optional logging

**Simplified example:**
```cpp
HSProblem {
  maximize = true;
  variables = { int[0,10], real[0,10] };
  objective = [](vector<double> x){ return 10*x[0] + 4*x[1]; };
  penalty = [](vector<double> x){ return 0.0; };
}
```

The evaluator ensures all variables, ranges, aliases, and expressions are valid and applies hard-constraint penalty logic for constraint violations.

---

## 4. Harmony Search Core

The **Harmony Search algorithm (HS)** is a metaheuristic optimization method inspired by musical improvisation.
It maintains a set of solutions called the *Harmony Memory (HM)* and iteratively improves them by generating new harmonies.

### 4.1 Core Concepts

| Parameter | Meaning |
|------------|----------|
| **HMS** | Harmony Memory Size - number of stored solutions |
| **HMCR** | Harmony Memory Consideration Rate - probability of selecting from HM |
| **PAR** | Pitch Adjustment Rate - probability of fine-tuning a variable |
| **MaxImp** | Maximum improvisations - total iterations |
| **N_Seg** | Number of segments used to compute pitch adjustment width |

### 4.2 Algorithmic Flow (Conceptual)
```
Initialize Harmony Memory (HM) with random feasible solutions
while (improvisation < MaxImp):
    new_harmony = []
    for each variable x_i:
        if rand() < HMCR:
            choose value from HM
            if rand() < PAR:
                adjust value slightly
        else:
            choose random value within bounds
    evaluate objective and constraints
    if new_harmony better than worst in HM:
        replace worst harmony
return best harmony in HM
```

### 4.3 HS-L Integration

In HS-L:
- The evaluator produces `HSProblem`, which defines the search space and objective evaluation
- HS core reads algorithmic parameters from `.hsparm` and CLI overrides
- Each candidate solution is validated via the generated penalty function
- The logger can record progress to TXT, CSV, and JSONL outputs
- The final optimized result is returned as an `HSResult`

**Result Object Example:**
```cpp
struct HSResult {
  std::vector<double> vars;
  double value;
  double cpu_time;
  double log_io_time;
};
```

---

## 5. From Definition to Solution

**End-to-end pipeline:**

```mermaid
flowchart TD
    A["User Script (.hs)"] --> B[Lexer / Parser]
    B --> C[AST]
    C --> D[Evaluator -> HSProblem]
    D --> E[Harmony Search Core]
    E --> F[HSResult]
```

### Example Execution
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs -p ./bin/parameter.hsparm --HMCR 0.9 --HMS 50
```

### Output
```
[INFO] Starting HS-L...
[HS-L] Run start | ...
Best value: ...
x[1] = ...
```

---

## 6. Why HS-L Matters

Unlike traditional optimization solvers requiring explicit function definitions in code, HS-L allows users to **declare** optimization problems directly in a script.  
This makes it suitable for quick experimentation, educational use, reproducible benchmark runs, and integration into larger metaheuristic workflows.
