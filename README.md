# ITS8080 Home Energy Management System

**Author:** Daniel Núñez
**Course:** Data Science for the Digital Energy Sector (ITS8080)

This repository contains the individual dataset and one notebook per task for the semester project. The project develops a home energy management system progressively: it begins by understanding household demand, solar photovoltaic generation and electricity prices, then moves towards forecasting and storage decisions. Each notebook follows the corresponding numbered task in the project brief.

## Layout

- `data/`: the three original files for individual dataset `261342` (training, forecast and optimisation).
- `taskNN_*.ipynb`: self-contained notebooks, added as each task is completed.
- `figures/`: figures exported by the notebooks.
- `requirements.txt`: pinned Python packages.

The notebooks are run from the repository root. The data files are read but not modified.

## Run locally

With Python 3.12 installed, create an environment and install the pinned packages:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open a task notebook and run its cells from top to bottom. The notebook viewer links below display the rendered notebook without installing Python.

## Tasks

| Task | Topic | GitHub | Notebook viewer |
|---|---|---|---|
| 1 | Introduction and digital transformation | [task01_introduction.ipynb](task01_introduction.ipynb) | [nbviewer](https://nbviewer.org/github/dnhCL/EDS_Course/blob/main/task01_introduction.ipynb) |
| 2 | Anatomy of the time series | Planned | Planned |
| 3 | Project plan | Planned | Planned |
| 4 | Visualisation | Planned | Planned |
| 5 | Data cleaning | Planned | Planned |
| 6 | Feature engineering | Planned | Planned |
| 7 | Baselines and evaluation protocol | Planned | Planned |
| 8 | Statistical modelling | Planned | Planned |
| 9 | Machine learning | Planned | Planned |
| 10 | Forecasting pipeline and uncertainty | Planned | Planned |
| 11 | Storage optimisation | Planned | Planned |
