# PythonProject

A collection of Python and Jupyter Notebook exercises covering core Python concepts and Pydantic data validation.

## Notebooks

| Notebook | Topics covered |
| --- | --- |
| [`04-Learning_Variables.ipynb`](04-Learning_Variables.ipynb) | Variables and type hints, numeric operations, strings, booleans, `None`, type conversion, f-strings, lists, dictionaries, nested data structures, sets, membership and comparison operators, and conditional statements |
| [`01-Learning_Loops.ipynb`](01-Learning_Loops.ipynb) | `for` and `while` loops, iterables, `enumerate`, `range`, batching, accumulation, `break`, `continue`, and list/dictionary comprehensions |
| [`02-Function & Data structures.ipynb`](02-Function%20%26%20Data%20structures.ipynb) | Functions, default parameters, `*args`, `**kwargs`, combined arguments and keyword arguments, list and dictionary methods, sets, tuple unpacking, `zip()`, and `min()`/`max()` |
| [`08-Pydantic.ipynb`](08-Pydantic.ipynb) | Pydantic `BaseModel`, typed fields, data validation and `ValidationError`, automatic type conversion, and model serialization with `model_dump()` |

## Getting started

### 1. Create an environment

```bash
python -m venv .venv
```

Activate it:

- macOS/Linux: `source .venv/bin/activate`
- Windows (Command Prompt): `.venv\Scripts\activate`
- Windows (PowerShell): `.venv\Scripts\Activate.ps1`

### 2. Install Jupyter

```bash
python -m pip install --upgrade pip
python -m pip install jupyter pydantic
```

### 3. Open a notebook

```bash
jupyter notebook
```

Then open any notebook from the repository root.

## Requirements

- Python 3
- Jupyter Notebook
- Pydantic (required for `08-Pydantic.ipynb`)

## Repository structure

```text
.
├── 00-Learning_Variables.ipynb
├── 01-Learning_Loops.ipynb
├── 02-Function & Data structures.ipynb
├── 08-Pydantic.ipynb
└── README.md
```
