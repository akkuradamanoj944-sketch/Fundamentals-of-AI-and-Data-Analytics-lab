# Data Cleaning and Manipulation with NumPy and Pandas

**Lab Experiment 2 — Fundamentals of AI and Data Analytics**

## Aim
Load and inspect the Titanic passenger dataset, clean missing values and duplicates, correct data types, filter and sort records, perform grouping and aggregation, compare NumPy vectorisation with a Python loop, and export cleaned results.

## Project structure

```text
Data_Cleaning_NumPy_Pandas/
├── data/
│   └── titanic.csv              # Downloaded by the notebook on first run
├── output/
│   ├── cleaned_titanic.csv      # Generated when notebook is executed
│   └── survival_summary.csv     # Generated when notebook is executed
├── Data_Cleaning_NumPy_Pandas.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Requirements
- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Internet connection for the first run only, to download the Titanic CSV if it is not already in `data/`.

## Setup

Open a terminal in this project folder and run:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Data_Cleaning_NumPy_Pandas.ipynb` and choose **Kernel → Restart & Run All** (or run cells from top to bottom).

## Dataset
The notebook downloads the 891-row, 15-column Titanic sample CSV from the Seaborn data repository when `data/titanic.csv` is missing:

https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv

The data repository describes these as sample datasets for Seaborn. Keep the source attribution if you redistribute the dataset.

## Work performed
1. Import NumPy and Pandas.
2. Load the Titanic CSV dataset.
3. Inspect shape, columns, data types and missing values.
4. Remove duplicate rows.
5. Correct selected data types.
6. Fill missing numerical and categorical values.
7. Filter survivors and first-class passengers.
8. Sort passengers by fare.
9. Group by sex and calculate summary statistics.
10. Calculate a 10% fare increase using NumPy vectorisation.
11. Calculate the same values using a Python loop.
12. Compare the calculations using `numpy.allclose()`.
13. Export the cleaned dataset and survival summary.

## Outputs
After executing all notebook cells, the `output/` folder will contain:
- `cleaned_titanic.csv`
- `survival_summary.csv`

## GitHub
Recommended: commit the notebook, README, requirements file, and source dataset after it has been downloaded. Generated CSV files may also be committed if your instructor expects the output files in the repository.

**Important:** The notebook in this ZIP is prepared for execution; its cell outputs are initially empty. Run all cells in Jupyter and save the notebook so GitHub displays the real execution results.
