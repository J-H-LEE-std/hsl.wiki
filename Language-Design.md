# Writing HS-L Scripts (.hs and .hsparm)

This guide provides practical examples for creating and running HS-L optimization scripts.

---

## 1. Overview

An HS-L optimization task usually consists of **two files**:

| File | Purpose |
|------|----------|
| `input.hs` | Defines the optimization problem (objective, variables, aliases, constraints) |
| `parameter.hsparm` | Defines Harmony Search parameters (HMS, HMCR, PAR, MaxImp, N_Seg) |

---

## 2. Creating `input.hs`

### Basic Structure
Every HS-L script follows the same section-oriented structure:
```
[OBJ] ...        # Objective function
[VAR] ...        # Variables and ranges
[CONST] ...      # Optional constant-like aliases
[FUNC] ...       # Optional reusable expression aliases
[ST] ...         # Optional constraints
[END]            # Marks the end of the program
```

### Example: Linear Optimization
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

**Explanation:**
- `[OBJ]` defines the goal - maximize `10x + 4y`
- `[VAR]` defines variables and their domains
- `[CONST]` defines a reusable constant-like alias
- `[FUNC]` defines a reusable expression alias
- `[ST]` defines optional constraints
- `[END]` marks the end of the file

---

## 3. Variables and Ranges

HS-L supports both single and range variables.

### Single variable
```hsl
[VAR] x, 0, 5, int
```
Declares one variable `x` between 0 and 5.

### Range variable
```hsl
[VAR] x[1..3], -5, 5, any
```
Declares `x[1]`, `x[2]`, and `x[3]` with the same bounds.

You can then reference them in the objective or constraints:
```hsl
[OBJ] min sum(i, 1, 3, x[i]^2)
[VAR] x[1..3], -5, 5, any
[END]
```

---

## 4. Using Built-in Functions

HS-L supports standard math functions, built-in constants, and aggregation helpers.

| Function | Example | Description |
|-----------|----------|-------------|
| `sin`, `cos`, `tan` | `sin(x) + cos(y)` | Trigonometric |
| `exp`, `log`, `log10` | `exp(x)` | Exponential and logarithmic |
| `abs`, `sqrt` | `abs(x - y)` | Absolute value and square root |
| `pi`, `e`, `inf` | `pi * r^2` | Built-in constants |
| `rand()` | `rand()` | Random number in `[0, 1]` |
| `sum(i, start, end, expr)` | `sum(i, 1, 5, i^2)` | Summation |
| `product(i, start, end, expr)` | `product(i, 1, 3, i)` | Product |

**Example:**
```hsl
[OBJ] min sum(i, 1, 5, x[i]^2)
[VAR] x[1..5], -10, 10, any
[END]
```

---

## 5. Adding Constraints

Constraints are optional, but useful for defining feasible regions.

```hsl
[ST] x + y <= 5
[ST] y >= 0
[ST] x <= 10
```
Each `[ST]` defines one constraint. You can include multiple constraints.

Comparators allowed: `<=`, `>=`, `<`, `>`, `==`, `=`, `!=`.

---

## 6. Creating `parameter.hsparm`

Harmony Search parameters control how the optimization behaves.
Each line is written as `key,value`.

### Example
```text
HMS,30
HMCR,0.95
PAR,0.7
MaxImp,30000
N_Seg,300
```

| Parameter | Description |
|------------|-------------|
| **HMS** | Harmony Memory Size (number of candidate solutions) |
| **HMCR** | Harmony Memory Consideration Rate |
| **PAR** | Pitch Adjustment Rate |
| **MaxImp** | Maximum improvisations (iterations) |
| **N_Seg** | Number of segments used for pitch adjustment width |

---

## 7. Complete Example

### `input.hs`
```hsl
[OBJ] max 10 * x + 4 * y
[VAR] x, 0, 10, int
[VAR] y, 0, 10, any
[ST] 10 * x + 5 * y <= 300
[END]
```

### `parameter.hsparm`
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

### Output
```
[INFO] Starting HS-L...
[HS-L] Run start | ...
Best value: ...
x[1] = ...
```

---

## 8. Tips and Common Mistakes

- Always end scripts with `[END]`
- Keep alias names simple identifiers
- `[FUNC]` is an expression alias, not a parameterized function declaration
- Indices in `[VAR] x[1..n]` must be integers
- Ensure all referenced variables are declared
- Ensure all indexed variables used by `sum` or `product` are defined
- Use commas (`,`) to separate parameters in `.hsparm`
- Use `-p` if you want to load a `.hsparm` file explicitly from the CLI
