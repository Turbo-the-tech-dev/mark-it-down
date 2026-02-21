# Claude Code — Python Guide

## Working with Python in Claude Code

Claude can write, debug, test, and optimize Python code across all domains — scripting, data science, web, automation, and more.

## Running Python

```bash
python3 script.py                    # Run a script
python3 -m pytest                    # Run tests
python3 -m venv venv                 # Create virtual environment
pip install pandas matplotlib        # Install packages
```

## Project Patterns

### Script (Single File)
```
"write a Python script to calculate NEC load requirements"
```

### Module (Package)
```
my_package/
├── __init__.py
├── calculator.py
├── models.py
└── utils.py
tests/
├── test_calculator.py
└── test_utils.py
requirements.txt
```

### Data Science
```
project/
├── data/
├── notebooks/
├── src/
│   ├── preprocessing.py
│   ├── analysis.py
│   └── visualization.py
└── requirements.txt
```

## Common Tasks

### Create Scripts
```
"write a Python script to parse CSV and generate a report"
"create a CLI tool with argparse for file conversion"
"build a web scraper for NEC code updates"
```

### Debug
```
"this script throws a KeyError on line 42, fix it"
"why is this function returning None?"
"add logging to trace the execution flow"
```

### Test
```
"write pytest tests for the calculator module"
"add edge case tests for division by zero"
"create a test fixture for database connections"
```

### Refactor
```
"convert this script to use classes"
"add type hints to all functions"
"replace the nested loops with list comprehensions"
```

## Python in This Workspace

### Imperial Load Auditor
```bash
python3 sovereign-circuit-academy/imperial_load_audit_v3.py
```
- 3-phase power calculations
- NEC 210.19(A)(1) — 125% continuous load rule
- NEC Article 517 — N+1 redundancy
- Pandas for data, Matplotlib for visualization

### Box Fill Calculator
```bash
python3 sovereign-circuit-academy/box_fill_calculator.py
```
- NEC 314.16 compliance

### Manual J Thermal
```bash
python3 sovereign-circuit-academy/manual_j_thermal.py
```
- HVAC thermodynamic calculations

## Package Management

### requirements.txt
```
"generate requirements.txt from imports in the project"
"check for outdated packages"
"find security vulnerabilities in dependencies"
```

### pip Commands
```bash
pip install -r requirements.txt      # Install all
pip freeze > requirements.txt        # Export current
pip install --upgrade package        # Update one
pip audit                            # Security check
```

## Virtual Environments

```bash
python3 -m venv venv
source venv/bin/activate    # Linux/Termux
pip install -r requirements.txt
```

Ask Claude:
```
"set up a virtual environment for this project"
```

## Data Analysis Patterns

### Pandas
```python
import pandas as pd

df = pd.read_csv('data.csv')
summary = df.groupby('category').agg({'value': ['mean', 'sum']})
```

### Matplotlib
```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
plt.bar(categories, values)
plt.savefig('chart.png')
```

### Ask Claude
```
"analyze this CSV and create a summary with charts"
"find correlations in the dataset"
"create a visualization of load distribution"
```

## Testing with pytest

```bash
python3 -m pytest                        # All tests
python3 -m pytest tests/test_calc.py     # Single file
python3 -m pytest -k "test_voltage"      # By name
python3 -m pytest --cov=src              # Coverage
python3 -m pytest -v                     # Verbose
```

## Linting & Formatting

```bash
pip install ruff
ruff check .                # Lint
ruff format .               # Format
```

Or ask Claude:
```
"lint this Python file and fix any issues"
"format this code to PEP 8"
```

## Python on Termux

```bash
pkg install python          # Termux native
# or in proot:
apt install python3 python3-pip
```

### Common Issues
- **numpy/pandas** — May need `pkg install python-numpy` on Termux
- **matplotlib** — Requires `pkg install matplotlib` or proot
- **No GUI** — Use `plt.savefig()` instead of `plt.show()`

---

*Python + Claude Code = rapid prototyping and analysis.*
