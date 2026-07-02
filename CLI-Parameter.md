# HS-L Command Line Interface (CLI) Reference

This document describes how to run HS-L from the command line and how CLI parameters interact with `.hsparm` settings.

---

## 1. Overview

HS-L provides a cross-platform command-line interface powered by **CLI11**.
You can control the input problem, Harmony Search parameters, and logging behavior directly from the terminal.

**Basic syntax:**
```bash
hsl [OPTIONS]
```

**Default behavior:**
- If no `--source` option is given, HS-L uses `input.hs` in the current directory.
- `--param` is optional. If it is not provided, HS-L falls back to built-in CLI defaults.

---

## 2. CLI Options

CLI options are easiest to understand in three groups: input options, optimization options, and logging options.

### 2.1 Input Options

These options decide which HS-L source file is executed and whether a separate parameter file is loaded. In practice, `--source` identifies the optimization model, while `--param` supplies Harmony Search parameters from disk.

| Option | Alias | Type | Default | Description |
|---------|--------|------|----------|--------------|
| `--source` | `-s` | string | `input.hs` | Path to the problem definition file (`.hs`) |
| `--param` | `-p` | string | none | Path to the Harmony Search parameter file (`.hsparm`) |

### 2.2 Optimization Options

These options affect how Harmony Search itself runs.
Use them when you want to control the search behavior directly from the command line without editing `.hsparm`. They map to the core Harmony Search parameters and reproducibility control.

| Option | Alias | Type | Default | Description |
|---------|--------|------|----------|--------------|
| `--HMS` |  | int | 30 | Harmony Memory Size |
| `--HMCR` |  | float | 0.95 | Harmony Memory Consideration Rate |
| `--PAR` |  | float | 0.7 | Pitch Adjustment Rate |
| `--max_iter` |  | int | 30000 | Maximum number of improvisations |
| `--seed` |  | int | random_device | Fix random seed for reproducibility |

### 2.3 Logging Options

These options control whether logs are written and how detailed they are.
They affect file output and text verbosity during execution. If you only want the final result on screen, these are the options you adjust first.

| Option | Alias | Type | Default | Description |
|---------|--------|------|----------|--------------|
| `--log_dir` |  | string | `logs` | Output directory for log files |
| `--log_prefix` |  | string | `hsl` | Prefix used for log file names |
| `--log_txt` |  | bool | `true` | Enable `.txt` log output |
| `--log_csv` |  | bool | `true` | Enable `.csv` log output |
| `--log_jsonl` |  | bool | `true` | Enable `.jsonl` log output |
| `--text_stride` |  | int | 10 | Stride for text iteration logs (`0` = every iteration) |
| `--quiet` |  | flag | off | Suppress iteration-summary text logs |

### 2.4 JSONL Logging Options

These options apply when JSONL logging is enabled.
They are primarily useful for benchmark runs, offline analysis, and GUI or tooling workflows that need structured iteration data instead of plain text summaries.

`json_mode` works as follows:
- `summary`: writes lightweight run-level events such as run start, new-best updates, and run end
- `snapshot`: writes periodic Harmony Memory snapshots based on `--json_stride`
- `full`: writes Harmony Memory snapshots at every iteration

In practice, `summary` is the smallest output, `snapshot` is the usual analysis mode, and `full` is the heaviest but most detailed mode.

| Option | Alias | Type | Default | Description |
|---------|--------|------|----------|--------------|
| `--json_mode` |  | string | `summary` | JSONL mode: `summary`, `snapshot`, `full` |
| `--json_flush_every` |  | int | 100 | Flush buffered JSONL every N iterations |
| `--json_buffer_bytes` |  | int | 4194304 | Flush JSONL when buffer reaches this size |
| `--reopen_on_flush` |  | flag | off | Reopen JSONL file on each flush |
| `--json_precision` |  | int | 6 | Floating-point precision in JSON logs |
| `--json_stride` |  | int | 50 | Snapshot stride for `snapshot` mode |

---

## 3. Example Usage

### Run with bundled example files
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs -p ./bin/parameter.hsparm
```

### Run with a custom source file and default CLI parameters
```bash
./bin/Windows/hsl.exe -s benchmark/engineering/hsl/F01_pressure_vessel.hs
```

### Optimization-focused runs

#### Override Harmony Search parameters directly from CLI
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --HMCR 0.9 --PAR 0.6 --HMS 50 --max_iter 50000
```

#### Fix the seed from CLI
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --seed 42
```

### Logging-focused runs

#### Disable file logging completely
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_txt false --log_csv false --log_jsonl false
```

#### Write logs to a custom directory and prefix
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_dir runlogs --log_prefix case01
```

#### Enable JSONL snapshot logging
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --json_mode snapshot --json_stride 50
```

#### Enable full JSONL logging
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --json_mode full
```

#### Reduce text log volume
```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --text_stride 50 --quiet
```

---

## 4. Parameter Precedence

When both `.hsparm` file **and CLI options** specify the same parameter, **CLI options always take precedence.**

| Source | Priority | Example |
|---------|-----------|----------|
| CLI argument | Highest | `--HMCR 0.8` overrides `.hsparm` value |
| `.hsparm` file | Fallback | Used only if the corresponding CLI option is not provided |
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
./bin/Windows/hsl.exe -s ./bin/input.hs -p ./bin/parameter.hsparm --HMCR 0.9 --HMS 50 --log_txt false --log_csv false --log_jsonl false
```

### Output
```
[INFO] Starting HS-L...
[HS-L] Run start | ...
Best value: ...
x[1] = ...
x[2] = ...
```

In this run, even though `HMCR` in `parameter.hsparm` was 0.95,
the CLI value `0.9` was used.

---

## 6. Notes
- All CLI parameters are optional.
- CLI arguments always override `.hsparm` values.
- If `--param` is omitted or the file is missing, HS-L warns and uses CLI defaults.
- If an error occurs (for example, file not found or syntax error), HS-L prints an `[Error]` message and exits with status code 1.
- Text, CSV, and JSONL logs are written under `logs/` by default unless disabled.
- `summary` JSON mode is the lightest mode, `snapshot` is periodic, and `full` records every HM snapshot.
- `--json_stride` is meaningful only for `snapshot` mode.

---

## 7. Quick Reference Summary

| Category | Option | Default | Description |
|-----------|---------|----------|--------------|
| Input Files | `--source`, `--param` | `input.hs`, none | File paths |
| Optimization | `--HMCR`, `--PAR`, `--HMS`, `--max_iter` | 0.95, 0.7, 30, 30000 | Algorithm parameters |
| Seed | `--seed` | random | Reproducibility control |
| Logging Files | `--log_dir`, `--log_prefix` | `logs`, `hsl` | Log output location |
| Logging Formats | `--log_txt`, `--log_csv`, `--log_jsonl` | true, true, true | Enable or disable each log format |
| JSONL Control | `--json_mode`, `--json_stride`, `--json_flush_every`, `--json_buffer_bytes`, `--reopen_on_flush`, `--json_precision` | `summary`, 50, 100, 4194304, off, 6 | JSONL logging behavior |
| Text Logging | `--text_stride`, `--quiet` | 10, off | Text log verbosity |
