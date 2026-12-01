# Volunteer Scheduling and Fairness Optimization

Original Python source for the master's thesis project. The author-selected `final.py` is preserved without changes to its contents or mathematical models.

## Project overview

The script generates synthetic volunteer availability and demand for homogeneous, heterogeneous and combined scenarios. It compares five Gurobi objectives involving use of if-necessary availability, missed opportunities, fairness gaps, variance, pairwise gaps and max-min tradeoffs, plus a GEKKO entropy formulation. It calculates fairness indicators and produces schedule visualizations and cross-objective comparison tables.

The supplied configuration uses five days with twelve hourly slots per day. At startup, the script asks for the number of volunteers and the preferred-availability percentage; it seeds NumPy with 42. The number and layout of slots are configured in the source.

## Run on Windows or in VS Code

Clone this repository, open its folder in VS Code and choose Terminal > New Terminal:

```powershell
git clone https://github.com/montazertirbati/volunteer-scheduling-thesis.git
cd volunteer-scheduling-thesis
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe final.py
```

If you already downloaded or cloned the repository, start with the environment creation command from its root folder. Enter the volunteer count and preferred percentage when prompted. Gurobi must be usable with an applicable license. GEKKO is configured with `remote=False`. Plots open interactively; the script also writes figures relative to the current working directory. Larger configurations may take substantial time and exceed solver license limits. Do not upload solver credentials or license files.

On macOS/Linux, create the environment with `python3`, then use `.venv/bin/python -m pip install -r requirements.txt` and `.venv/bin/python final.py`.

## Repository contents

- `final.py`: original author-selected thesis code.
- `requirements.txt`: thesis-specific dependencies.
- `.gitignore`: excludes local environments, solver credentials and generated outputs.

## Verification and research status

- Source syntax was checked with Python's AST parser before the original upload.
- Migration was verified by comparing the GitHub source content with the previously uploaded author-selected file.
- Full optimization, plot generation and thesis results have not been independently reproduced in this transfer.
- Synthetic generation does not establish that every generated instance satisfies all capacity constraints jointly.
- This is preserved research source, not a refactored library. A successful parse does not validate solver execution or the mathematical interpretation of every objective and metric.
- Dependencies are not version-locked because a complete original environment specification was not supplied.

Original source SHA-256: `b60ecd1cda220ddf651e7c65bfd40b4d6dfe8dd8c0f17793544f53ada43f644d`.

Only code and documentation are included. Thesis PDFs and presentation slides are not published here. No new license or university endorsement is asserted.

The separate [data science coursework portfolio](https://github.com/montazertirbati/data-science-portfolio) contains the Python and R exercises.
