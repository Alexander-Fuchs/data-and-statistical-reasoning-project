# Project 2: Data and Statistical Reasoning

## Project Description

In this project i build on the climate-data foundation from Project 1 by doing a proper statistical analysis of an extreme-weather dataset. The focus shifts from workflow building to descriptive statistics, three visualizations and a hypothesis test, with the analysis written up for both technical and non-technical readers.

Dataset used:

- **NOAA Storm Events Database** (extreme weather in the United States): <https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/>

The data files (five yearly CSVs, ±60 MB compressed) are downloaded automatically by the notebook into a local `data/` folder on first run, rather than committed to the repository, to keep clones lightweight.

## How to Run

This project was developed and tested with **Python 3.12**.

1. Clone this repository and `cd` into it.
2. (Recommended) create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `analysis.ipynb` in Jupyter (or VS Code / Cursor) and run all cells from top to bottom.

## Requirements

The exact package versions used to produce the notebook are pinned in `requirements.txt`. To install them, or to regenerate the file from your own environment after adding a package:

```bash
pip install -r requirements.txt
pip freeze > requirements.txt
```
