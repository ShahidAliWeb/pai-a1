# PAI Assignment 1 - Student Marks Analysis (NumPy)

Student 1: Shahid Ali (ID: CSD-241043)
Student 2: Wazeer Ali (ID: CSD-241013)

## Part (a): Virtual environment - commands used

```bash
python -m pip install uv
mkdir pai-a1
cd pai-a1
uv venv .venv
.\.venv\Scripts\Activate.ps1
```

**Why a virtual environment?**
A virtual environment keeps the libraries of one project separate from other projects, so different versions do not conflict with each other.
It also keeps the system Python clean and lets anyone recreate the same setup from requirements.txt.

## Part (b): Install libraries

```bash
uv pip install numpy pandas matplotlib ipykernel
uv pip freeze > requirements.txt
python check_env.py
```

## Files

- `.gitignore`
- `README.md`
- `requirements.txt`
- `check_env.py`
- `students.csv`
- `analysis.ipynb`