# Writing HS-L Scripts (.hs and .hsparm)

This guide provides practical examples for creating and running HS-L optimization scripts.

---

## 1. Overview

An HS-L optimization task consists of **two files**:

| File | Purpose |
|------|----------|
| `input.hs` | Defines the optimization problem (objective, variables, constraints) |
| `parameter.hsparm` | Defines Harmony Search parameters (HMS, HMCR, PAR, etc.) |


---

## 2. Creating `input.hs`

### Basic Structure
Every HS-L script follows the same section order:
```
[OBJ] ...      # Objective function
[VAR] ...      # Variables and ranges
[ST]  ...      # (Optional) Constraints
[END]          # Marks the end of the program
```

### Example: Linear Optimization
```hsl
[OBJ] max 10 * x + 4 * y
[VAR] x, 0, 10, int
[VAR] y, 0, 10, any
[ST] 10 * x + 5 * y <= 300
[END]
```

**Explanation:**
- `[OBJ]` defines the goal – maximize `10x + 4y`
- `[VAR]` defines variables and their domains
  - `x` ranges from 0 to 10, integer
  - `y` ranges from 0 to 10, continuous (any)
- `[ST]` is an optional constraint (`10x + 5y <= 300`)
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
Declares 3 variables: `x[1]`, `x[2]`, and `x[3]`. In this case, the range of `x[1]`, `x[2]`, and `x[3]` is defined identically(In example, `x[1]`, `x[2]`, and `x[3]` all set between -5 and 5.)

You can then reference them in the objective or constraints:
```hsl
[OBJ] min sum(i, 1, 3, x[i]^2)
[VAR] x[1..3], -5, 5, any
[END]
```

---

## 4. Using Built-in Functions

HS-L supports many standard math functions and constants.

| Function | Example | Description |
|-----------|----------|-------------|
| `sin`, `cos`, `tan` | `sin(x) + cos(y)` | Trigonometric |
| `exp`, `log`, `log10` | `exp(x)` | Exponential and logarithmic |
| `abs`, `sqrt` | `abs(x - y)` | Absolute value, square root |
| `pi`, `e` | `pi * r^2` | Built-in constants |
| `rand()` | `rand()` | Random number 0–1 |
| `sum(i, start, end, expr)` | `sum(i, 1, 5, i^2)` | Summation (Σ) |
| `product(i, start, end, expr)` | `product(i, 1, 3, i)` | Product (Π) |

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

Comparators allowed: `<=`, `>=`, `<`, `>`, `==`, `!=`.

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
| **HMCR** | Harmony Memory Consideration Rate (0–1) |
| **PAR** | Pitch Adjustment Rate (0–1) |
| **MaxImp** | Maximum improvisations (iterations) |
| **N_Seg** | Number of segments (optional reporting interval) |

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
.\hsl.exe -i input.hs -p parameter.hsparm # for Windows
./hsl-linux -i input.hs -p parameter.hsparm # for macOS
./hsl-linux -i input.hs -p parameter.hsparm # for Linux
```
Expected Output:

### Output
```
=== Harmony Search Result ===
Best value: -0.0663723
  x1 = -0.00438216
  x2 = -0.0136801
  x3 = -0.0113302
CPU Time: 1.22576 sec
```

---

## 8. Tips and Common Mistakes

- Always end scripts with `[END]`.
- The order `[OBJ] → [VAR] → [ST] → [END]` must be preserved.
- Indices in `[VAR] x[1..n]` must be integers only.
- Ensure all variables referenced in expressions are declared.
- Use commas (`,`) to separate parameters in `.hsparm`.


