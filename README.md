# ITS8080 semester project: Home Energy Management System

Daniel Núñez H. · Student code 261342EAXD · Dataset 261342

`ITS8080_project.ipynb` contains the code for Tasks 1–11.

- Notebook viewer: [nbviewer](https://nbviewer.org/github/dnhCL/EDS_Course/blob/main/ITS8080_project.ipynb)
- Data: `data/` (`261342_training.csv`, `261342_forecast.csv`, `261342_optimization.csv`)
- Packages: `requirements.txt` (Python 3.12)

## Run

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:OMP_NUM_THREADS = '1'; $env:OPENBLAS_NUM_THREADS = '1'; $env:MKL_NUM_THREADS = '1'
jupyter lab
```

Run the notebook from top to bottom in a fresh kernel. Random seeds are fixed (42). One thread keeps the SARIMA fits identical on any machine.
