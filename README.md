# Python Programming Fundamentals — ITMO University, Fall 2026

## About the Course

Five coursework notebooks from ITMO University's introductory Python course in Fall 2026. The assignments progress from core Python and tabular data manipulation to exploratory analysis, interactive visualization, and feature preparation. [Instructor's course repository](https://github.com/lyutovad/itmo-python-minor)

## Technologies & Tools

- **Python and Jupyter Notebook** for writing and running the analyses
- **NumPy and pandas** for arrays, data cleaning, and tabular transformations
- **Plotly Express** for interactive charts
- **scikit-learn** for feature scaling
- **Git and GitHub** for branches, commits, and pull requests

## Practical Assignments

| Assignment | Topic | Description |
| --- | --- | --- |
| [HW 1](01_python_basics/homework_1_Sinitsyn.ipynb) | Python Fundamentals and Data Cleaning | Clean a list of order records with reusable functions, summarize paid orders, and check edge cases. |
| [HW 2](02_numpy_pandas/homework_2.ipynb) | NumPy and pandas | Calculate order-line totals with NumPy, then inspect, filter, and sort a tabular orders dataset with pandas. |
| [HW 3](03_titanic_analysis/hw_3.ipynb) | Titanic Data Analysis | Derive family-size and fare features, filter passenger records, and explore fares, survival, and correlations with Plotly. |
| [HW 4](04_airbnb_analysis/hw4.ipynb) | Airbnb Data Quality and EDA | Profile New York City listings, assess missing values and duplicates, and investigate price distributions and potential outliers. |
| [HW 5](05_feature_engineering/hw5.ipynb) | Feature Engineering and Data Preprocessing | Derive listing-level features, encode categorical variables, and compare standard and min–max scaling. |

## Key Skills

Python collections and functions, data cleaning and validation, array and DataFrame transformations, exploratory data analysis and visualization, categorical encoding and feature scaling, and a branch-and-pull-request workflow.

## Getting Started

Use Python 3.12, the version used to verify the notebooks.

```bash
git clone https://github.com/sinitsyn12/itmo_python.git
cd itmo_python
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On Windows PowerShell, create the environment with `py -3.12 -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1`. In Jupyter, open an assignment from its folder and select **Restart Kernel and Run All Cells**. Run each notebook with its own folder as the working directory so its relative CSV paths resolve. Run HW 3 and HW 4 in Jupyter to view the interactive charts.

## Data Sources

- **HW 1 and HW 2:** Fictional order records from the course. HW 1 has its records inline. HW 2 uses the [course-provided orders CSV](https://github.com/lyutovad/itmo-python-minor/blob/main/Homeworks/hw2_orders.csv).
- **HW 3:** [Titanic Dataset by M Yasser H on Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset), CC0.
- **HW 4 and HW 5:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), New York City listings, CC BY 4.0. Both assignments use the same course snapshot. [Source and attribution](data/listings-attribution.txt)
