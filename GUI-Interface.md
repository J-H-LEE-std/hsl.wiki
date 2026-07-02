# Overview

The **HS-L GUI** is the graphical user interface wrapper of HS-L written in C++.  
It removes the inconvenience of the CLI workflow and enables users to write, run, and inspect HS-L scripts in a fully interactive environment.

## 1. Introduction to HS-L GUI

The HS-L GUI is built using **wxWidgets** and provides a lightweight environment to work with HS-L scripts without needing the command line directly.

<img width="800" height="450" alt="guipresent" src="https://github.com/user-attachments/assets/5c1d02a8-c020-4bb8-8f0a-1f325ad72796" />

### Features
- Write or load `.hs` source files
- Save or export edited `.hs` source files
- Load and edit `.hsparm` parameter files
- Export `.hsparm` parameter files
- Run optimization tasks with a single click
- View the best value and variable assignments
- View execution log output inside the GUI
- Optional seed fixing for reproducibility
- Configure logging options for TXT, CSV, and JSONL output
- Consistent with CLI behavior internally

## 2. GUI Workflow

1. Write or Load the Source Script  
You may type directly into the built-in source editor or open an `.hs` file.

2. Adjust Options  
All Harmony Search parameters can be modified inside the **Parameter** window:
<img width="342" height="230" alt="image" src="https://github.com/user-attachments/assets/d1941a94-3a5d-4d44-878b-c6479641e298" />

- HMS
- HMCR
- PAR
- MaxImp
- N_Seg

You can also set options in the main control panel:
- Seed (optional and reproducible)

3. Configure Logging  
The **Log Option** dialog lets you control runtime logging behavior:
- Enable or disable logging
- Enable TXT logging
- Enable CSV logging
- Enable JSONL logging
- Choose JSON mode: `Summary`, `Snapshot`, or `Full`
- Set snapshot stride
- Set JSON flush interval
- Set JSON buffer size
- Set JSON precision
- Enable reopen-on-flush
- Enable quiet mode

4. Run the Optimization  
Press **Run** to execute the script.  
The interpreter processes the input automatically, and the result appears in:

- **Result Panel** - best value, variable assignments, CPU time, and log I/O time
- **Execution Log Panel** - status lines and selected progress output

The GUI console is intentionally filtered. For full iteration-level logging, enable text logs in the log option dialog.
