# Overview

The **HS-L GUI** is the graphical user interface wrapper of HS-L written in C++.  
It removes the inconvenience of the CLI workflow and enables users to write, run, and inspect HS-L scripts in a fully interactive environment.

## Introduction to HS-L GUI

The HS-L GUI is built using **wxWidgets** and provides a simple, lightweight environment to work with HS-L scripts without needing the command line.

<img width="800" height="450" alt="guipresent" src="https://github.com/user-attachments/assets/5c1d02a8-c020-4bb8-8f0a-1f325ad72796" />

### Features
- Write or load `.hs` source files  
- Load and edit `.hsparm` parameter files  
- Run optimization tasks with a single click  
- View the best value and all variable assignments  
- Optional seed fixing for reproducibility  
- Fully standalone (no CLI required)  
- Consistent with CLI behavior internally 

## GUI Workflow

1. Write or Load the Source Script
You may type directly into the built-in source editor or open an `.hs` file.

2. Adjust Options
All Harmony Search parameters can be modified inside the **Option** window:

- HMS  
- HMCR  
- PAR  
- MaxImp  
- Seed (optional and reproducible)

3. Run the Optimization
Press **Run** to execute the script.  
The interpreter processes the input automatically, and the result appears in:

- **Result Panel** — best value + variable assignments  
- **(Upcoming)** Log Panel — detailed step-by-step execution logs  