# HS-L Command Line Interface (CLI) Reference

This document describes how to run HS-L from the command line and how CLI parameters interact with `.hsparm` settings.

---

## 1. Overview

HS-L provides a cross-platform command-line interface powered by **CLI11**.
You can control both the input problem and Harmony Search parameters directly through the terminal.

**Basic syntax:**
```bash
hsl [OPTIONS]
```

**Default behavior:**
- If no options are given, HS-L searches for `input.hs` and `parameter.hsparm` in the current directory.

---

## 2. CLI Options

| Option | Alias | Type | Default | Description |
|---------|--------|------|----------|--------------|
| `--source` | `-s` | string | `input.hs` | Path to the problem definition file (.hs) |
| `--param` | `-p` | string | `parameter.hsparm` | Path to the Harmony Search parameter file (.hsparm) |
| `--HMCR` |  | float | 0.95 | Harmony Memory Consideration Rate |
| `--PAR` |  | float | 0.7 | Pitch Adjustment Rate |
| `--HMS` |  | int | 30 | Harmony Memory Size (number of harmonies) |
| `--max_iter` |  | int | 30000 | Maximum number of improvisations (iterations) |
| `--seed` |  | int | (random) | Fixing seed for reproducibility |

---

## 3. Example Usage

### Run with default files
```bash
./hsl
```
Equivalent to:
```bash
./hsl -s input.hs -p parameter.hsparm
```

### Run with custom input files
```bash
./hsl -s examples/nonlinear.hs -p examples/config.hsparm
```

### Override parameters directly from CLI
```bash
./hsl --HMCR 0.9 --PAR 0.6 --HMS 50 --max_iter 50000
```

### Fixing seed from CLI
```bash
./hsl --HMCR 0.9 --PAR 0.6 --HMS 50 --max_iter 50000 --seed 42
```

---

## 4. Parameter Precedence

When both `.hsparm` file **and CLI options** specify the same parameter, **CLI options always take precedence.**

| Source | Priority | Example |
|---------|-----------|----------|
| CLI argument | Highest | `--HMCR 0.8` overrides `.hsparm` value |
| `.hsparm` file | Fallback | Used only if CLI option not provided |
| Default value | Lowest | Used when neither is provided |

**Example:**
If `parameter.hsparm` contains `HMCR,0.95`, but the command line includes `--HMCR 0.9`,
the runtime value becomes **0.9**.

---

## 5. Example Session

### Example Files
`input.hs`
```hsl
[OBJ] max 10 * x + 4 * y
[VAR] x, 0, 10, int
[VAR] y, 0, 10, any
[ST] 10 * x + 5 * y <= 300
[END]
```

`parameter.hsparm`
```text
HMS,30
HMCR,0.95
PAR,0.7
MaxImp,30000
```

### Execution
```bash
./hsl -s input.hs -p parameter.hsparm --HMCR 0.9 --HMS 50
```

### Output
```
[INFO] Starting HS-L...
=== Harmony Search Result ===
Best value: 56.0000
x1 = 4
x2 = 6.4
CPU Time: 0.05 sec
```

In this run, even though `HMCR` in `parameter.hsparm` was 0.95,
the CLI value `0.9` was used.

---

## 6. Notes
- All CLI parameters are optional.
- CLI arguments always override `.hsparm` values.
- If an error occurs (e.g., file not found or syntax error), HS-L prints an `[ERROR]` message and exits with status code 1.
- `stdout` shows main results; `stderr` prints diagnostic information.

---

## 7. Quick Reference Summary

| Category | Option | Default | Description |
|-----------|---------|----------|--------------|
| Input Files | `--source`, `--param` | `input.hs`, `parameter.hsparm` | File paths |
| Optimization | `--HMCR`, `--PAR`, `--HMS`, `--max_iter` | 0.95, 0.7, 30, 30000 | Algorithm parameters |
| Seed | `--seed` | (random) | Arguments for reproducibility |
