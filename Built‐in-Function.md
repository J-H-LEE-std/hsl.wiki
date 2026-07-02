# HS-L Built-in Functions and Constants

This document lists all built-in mathematical functions and constants available in HS-L.
These can be used directly inside `[OBJ]`, `[ST]`, `[CONST]`, `[FUNC]`, or any valid expression.

---

## 1. Built-in Constants
| Constant | Value | Description |
|-----------|--------|-------------|
| `pi` | 3.141592653589793... | Circle constant |
| `e`  | 2.718281828459045... | Euler's number |
| `inf` | infinity | Positive infinity |

**Usage examples:**
```hsl
[OBJ] max pi * r^2
[VAR] r, 0, 10, any
[END]
```

---

## 2. Basic Math Functions
| Function | Example | Description |
|-----------|----------|-------------|
| `abs(x)` | `abs(x - y)` | Absolute value |
| `sqrt(x)` | `sqrt(x^2 + y^2)` | Square root |
| `exp(x)` | `exp(1)` | Exponential (`e^x`) |
| `log(x)` | `log(x)` | Natural logarithm |
| `log10(x)` | `log10(x)` | Base-10 logarithm |

---

## 3. Trigonometric Functions
| Function | Example | Description |
|-----------|----------|-------------|
| `sin(x)` | `sin(pi / 2)` | Sine |
| `cos(x)` | `cos(pi)` | Cosine |
| `tan(x)` | `tan(pi / 4)` | Tangent |
| `asin(x)` | `asin(0.5)` | Arc-sine |
| `acos(x)` | `acos(0.5)` | Arc-cosine |
| `atan(x)` | `atan(1)` | Arc-tangent |

---

## 4. Hyperbolic Functions
| Function | Example | Description |
|-----------|----------|-------------|
| `sinh(x)` | `sinh(1)` | Hyperbolic sine |
| `cosh(x)` | `cosh(1)` | Hyperbolic cosine |
| `tanh(x)` | `tanh(1)` | Hyperbolic tangent |

---

## 5. Rounding and Utility Functions
| Function | Example | Description |
|-----------|----------|-------------|
| `floor(x)` | `floor(2.7)` | Largest integer less than or equal to `x` |
| `ceil(x)` | `ceil(2.3)` | Smallest integer greater than or equal to `x` |
| `round(x)` | `round(3.6)` | Nearest integer |
| `sign(x)` | `sign(x - y)` | Returns `1` if positive, `-1` if negative, `0` if zero |
| `rand()` | `rand()` | Random number between `0` and `1` |

---

## 6. Aggregation Functions
These are special functions implemented within the evaluator to support **summation** and **product** operations.

| Function | Syntax | Description |
|-----------|---------|-------------|
| `sum(i, start, end, expr)` | `sum(i, 1, 3, x[i]^2)` | Computes the summation of an expression across integer indices |
| `product(i, start, end, expr)` | `product(i, 1, 3, x[i])` | Computes the product of an expression across integer indices |

**Rules:**
- The first argument must be an identifier (loop variable)
- **Caution**: The loop variable name must not conflict with any declared decision variable names (e.g., using `sum(x, 1, 3, x^2)` when `x` is a decision variable is not allowed) as it can cause scope-erasure errors.
- `start` and `end` are evaluated and treated as integers
- The loop variable is rebound dynamically for each iteration
- All indexed variables used in the expression must be declared

**Example:**
```hsl
[OBJ] min sum(i, 1, 5, x[i]^2)
[VAR] x[1..5], -10, 10, any
[END]
```

---

## 7. Function Evaluation Behavior
- Standard built-in functions evaluate their arguments first and then call the bound implementation
- `sum` and `product` evaluate their loop body repeatedly with dynamic loop-variable binding
- If an unknown function name is used, HS-L throws:
  ```
  Unknown function: functionName
  ```
- When evaluating identifiers, runtime variables are checked first, then user aliases, then built-in constants

---

## 8. Summary
| Category | Functions |
|-----------|------------|
| **Arithmetic** | `abs`, `sqrt`, `exp`, `log`, `log10` |
| **Trigonometric** | `sin`, `cos`, `tan`, `asin`, `acos`, `atan` |
| **Hyperbolic** | `sinh`, `cosh`, `tanh` |
| **Rounding/Utility** | `floor`, `ceil`, `round`, `sign`, `rand` |
| **Aggregation** | `sum`, `product` |
| **Constants** | `pi`, `e`, `inf` |

You can freely combine these functions in expressions inside `[OBJ]`, `[ST]`, `[CONST]`, `[FUNC]`, or `[VAR]` bounds.
