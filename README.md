# Sea Level Predictor

An introductory regression project using historical sea-level measurements.

**Tools:** pandas, SciPy, Matplotlib  
**Project:** freeCodeCamp — Data Analysis with Python

## Approach

- Plots the historical CSIRO-adjusted sea-level series.
- Fits two ordinary least-squares regression lines using all available years and observations from 2000 onward.
- Extends both fitted lines through 2050 to compare simple linear projections.

## Dataset and interpretation

The course-supplied `epa-sea-level.csv` is included. The projections are an educational linear extrapolation, not a comprehensive climate forecast.

## Repository contents

- [`sea_level_predictor.py`](sea_level_predictor.py) — analytical implementation
- [`main.py`](main.py) — demonstration and test entry point
- [`test_module.py`](test_module.py) — course-provided unit tests
- [`requirements.txt`](requirements.txt) — original dependencies from the project environment

## Saved visualisations

### Sea-level data and regression lines

![Sea-level data and regression lines](sea_level_plot.png)

## Run locally

From the repository directory, use a Python environment compatible with the original dependency versions:

```bash
python -m pip install -r requirements.txt
python main.py
```

The entry point runs the supplied unit tests. Some dependencies are pinned to older versions, so a compatible Python version or an isolated environment may be needed. The source code and original tests have been preserved.

## Attribution

Implemented as part of the [freeCodeCamp project challenge](https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/sea-level-predictor), using its provided starter structure, datasets (where applicable) and tests.

[Back to Python portfolio](https://github.com/alfiyafidhu/Python)
