# HS-L Logging Reference

This document explains how HS-L writes runtime logs, what each log format contains, and how logging options change the output.

---

## 1. Overview

HS-L can write optimization logs in three formats:
- Plain text log (`.txt`)
- Iteration summary log (`.csv`)
- Structured event log (`.jsonl`)

Logging is available from both the CLI and GUI.  
The same logging backend is used internally, so the file formats and option meanings are consistent across both interfaces.

By default, HS-L writes logs under the `logs/` directory beside the program binary.

---

## 2. Log Files

### 2.1 File Naming

Each run creates file names based on:
- log prefix
- timestamp
- random seed

The generated pattern is:

```text
{log_prefix}_{timestamp}_seed{seed}.txt
{log_prefix}_{timestamp}_seed{seed}.csv
{log_prefix}_{timestamp}_seed{seed}.jsonl
```

Example:

```text
hsl_20260629_153012_seed42.txt
hsl_20260629_153012_seed42.csv
hsl_20260629_153012_seed42.jsonl
```

### 2.2 Log Directory

The output directory is controlled by `--log_dir`.

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_dir runlogs
```

If the directory does not exist, HS-L tries to create it automatically.  
If directory creation or file opening fails, HS-L prints a warning and continues running when possible.

---

## 3. Text Log (`.txt`)

The text log is the most human-readable logging format.

### 3.1 Main Contents

The text log may contain:
- run start summary
- generated log file paths
- periodic iteration summaries
- new-best notifications
- run end summary

Typical lines look like:

```text
[HS-L] Run start | seed=42 | hms=30 | hmcr=0.95 | par=0.7 | max_iter=30000 | source=./bin/input.hs
[HS-L] Text log file: logs/hsl_20260629_153012_seed42.txt
[Iter 10] best=123.45, avg=118.02
[NEW BEST] iter=17, value=125.11, vector=[1,2,3]
[HS-L] Run finished | best=130.4
```

### 3.2 Text Logging Options

| Option | Default | Description |
|--------|---------|-------------|
| `--log_txt` | `true` | Enable or disable `.txt` output |
| `--text_stride` | `10` | Write iteration summaries every N iterations |
| `--quiet` | off | Suppress periodic iteration-summary text logs |

### 3.3 `text_stride` Behavior

- `--text_stride 10`: write every 10 iterations
- `--text_stride 50`: write every 50 iterations
- `--text_stride 0`: write every iteration

Even when `quiet` is enabled, HS-L may still emit important run-level messages such as run start, file paths, and run end.

---

## 4. CSV Log (`.csv`)

The CSV log is intended for lightweight numeric analysis.

### 4.1 Format

The CSV file always starts with:

```text
iter,best,avg
```

Each later row contains:
- `iter`: iteration number
- `best`: best objective value at that iteration
- `avg`: average objective value of the Harmony Memory at that iteration

Example:

```text
iter,best,avg
1,102.1,95.3
2,104.8,96.0
3,104.8,96.4
```

### 4.2 CSV Logging Option

| Option | Default | Description |
|--------|---------|-------------|
| `--log_csv` | `true` | Enable or disable `.csv` output |

CSV rows are written per iteration when CSV logging is enabled.

---

## 5. JSONL Log (`.jsonl`)

The JSONL log is the structured logging format for analysis tools, benchmark workflows, and post-processing.

Each line is one standalone JSON object.

### 5.1 Main Record Types

HS-L currently writes the following JSONL record types:
- `run_header`
- `new_best`
- `hm_snapshot`
- `run_footer`

### 5.2 `run_header`

This record is written at the beginning of a run and captures reproducibility-related metadata.

Example:

```json
{"type":"run_header","sourcefile":"./bin/input.hs","parameter":{"hms":30,"hmcr":0.95,"par":0.7,"maxiter":30000},"seed":42}
```

Fields:
- `sourcefile`: source file path used in the run
- `parameter.hms`: Harmony Memory Size
- `parameter.hmcr`: Harmony Memory Consideration Rate
- `parameter.par`: Pitch Adjustment Rate
- `parameter.maxiter`: maximum improvisation count
- `seed`: actual seed used for the run

### 5.3 `new_best`

This record is written when a better harmony is found.

Example:

```json
{"type":"new_best","iteration":17,"best_value":125.11,"best_vector":[1,2,3]}
```

Fields:
- `iteration`: iteration where the improvement occurred
- `best_value`: new best objective value
- `best_vector`: decision-variable vector of the new best harmony

### 5.4 `hm_snapshot`

This record stores a Harmony Memory snapshot.

Example:

```json
{"type":"hm_snapshot","iteration":50,"hm":[{"vector":[1,2,3],"optima":120.2},{"vector":[2,2,3],"optima":118.7}],"best":{"index":0,"optima":120.2},"avg":116.9}
```

Fields:
- `iteration`: iteration number of the snapshot
- `hm`: full Harmony Memory at that point
- `hm[].vector`: decision-variable vector of one harmony
- `hm[].optima`: objective value of that harmony
- `best.index`: index of the best harmony inside `hm`
- `best.optima`: best objective value in that snapshot
- `avg`: average objective value of the Harmony Memory

### 5.5 `run_footer`

This record is written near the end of a run and stores timing information.

Example:

```json
{"type":"run_footer","cpu_time_sec":0.842913,"log_io_sec":0.031552}
```

Fields:
- `cpu_time_sec`: optimization-side elapsed CPU time
- `log_io_sec`: accumulated logging I/O time

---

## 6. JSONL Modes

`--json_mode` controls how much JSONL data is written.

| Mode | Description |
|------|-------------|
| `summary` | Write only run-level structured events such as `run_header`, `new_best`, and `run_footer` |
| `snapshot` | Write summary events plus periodic `hm_snapshot` records |
| `full` | Write summary events plus `hm_snapshot` records at every iteration |

### 6.1 Summary Mode

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --json_mode summary
```

Use this mode when:
- you want compact structured logs
- you only need reproducibility metadata and best-update history

### 6.2 Snapshot Mode

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --json_mode snapshot --json_stride 50
```

Use this mode when:
- you want periodic Harmony Memory states
- you want lower output volume than full iteration snapshots

### 6.3 Full Mode

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --json_mode full
```

Use this mode when:
- you need per-iteration Harmony Memory history
- you are doing detailed convergence or visualization analysis

This mode creates the largest output.

---

## 7. JSONL Buffering and Flush Options

JSONL logging is buffered before being written to disk.

### 7.1 Related Options

| Option | Default | Description |
|--------|---------|-------------|
| `--json_flush_every` | `100` | Flush JSON buffer every N iterations |
| `--json_buffer_bytes` | `4194304` | Flush when the buffered JSON size reaches this many bytes |
| `--reopen_on_flush` | off | Close and reopen the JSONL file on each flush |
| `--json_precision` | `6` | Floating-point precision used in JSON output |
| `--json_stride` | `50` | Snapshot interval used in `snapshot` mode |

### 7.2 Flush Behavior

HS-L flushes the buffered JSONL data when one of these conditions is met:
- the iteration reaches the `json_flush_every` interval
- the internal JSON buffer reaches `json_buffer_bytes`
- the run ends and streams are flushed

### 7.3 `reopen_on_flush`

`--reopen_on_flush` closes and reopens the JSONL file on each flush.

This is mainly useful when:
- another process is reading the file during the run
- you want more conservative file-write behavior

It may increase I/O overhead.

---

## 8. Logging from GUI

The GUI exposes the same major logging controls:
- TXT logging
- CSV logging
- JSONL logging
- JSON mode selection
- snapshot stride
- flush interval
- buffer size
- precision
- reopen-on-flush
- quiet mode

The GUI execution log panel is filtered for readability.  
For complete log data, check the generated log files instead of relying only on the on-screen console.

---

## 9. Typical Usage Patterns

### Minimal file logging

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_txt false --log_csv false --log_jsonl false
```

### Human-readable run monitoring

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_txt true --log_csv false --log_jsonl false --text_stride 20
```

### Benchmark-oriented structured logging

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_jsonl true --json_mode snapshot --json_stride 50 --log_prefix bench01
```

### Detailed convergence capture

```bash
./bin/Windows/hsl.exe -s ./bin/input.hs --log_jsonl true --json_mode full --log_csv true
```

---

## 10. Notes

- Logging is enabled by format, not by a single global on/off switch.
- `summary` mode does not write `hm_snapshot` records.
- `snapshot` mode uses `--json_stride`; `full` mode ignores that stride and logs every iteration.
- `quiet` only suppresses periodic iteration-summary text lines.
- If JSONL writing fails during execution, HS-L disables further JSON logging and prints a warning.
- Log file creation failures do not necessarily stop the optimization run itself.
