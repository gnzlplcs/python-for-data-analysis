# Python for Data Analysis - Study Lab

Hands-on study environment using **NumPy**, **pandas**, and **Jupyter Notebooks** in VS Code, following *Python for Data Analysis* (Wes McKinney) and Kaggle Learn exercises.

## Environment

To create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate pydata
```

## Tools & Datasets

* **Stack:** Python, NumPy, pandas, Jupyter Notebooks, VS Code, and Git/GitHub.
* **Practice Datasets:**
  * `titanic` (`test.csv`)
  * `wine-reviews` (`reviews`)

## Study Progress

### NumPy

* Array fundamentals and vectorized operations (`ch04_numpy_basics.ipynb`).
* Conditional logic with `np.where` vs. `if/else` loops.
* Basic benchmarking with `%timeit` (`for` loops vs. list comprehension vs. NumPy).

### pandas

* Creating, reading, and writing CSV files (`read_csv`, `to_csv`).
* Basic inspection (`head`, `shape`, `info`, `describe`).
* Indexing and selection (`loc`, `iloc`, slicing, and boolean filtering with `.isin()`).
* Summary functions (`mean`, `median`, `count`, `len`, `value_counts`, `nunique`).
* Transformation and grouping: `map()`, `apply()`, `groupby()`, `.agg()`, and `idxmax()`.

## Next Steps

* Data types and handling missing values (`NaN`).
* Sorting (`sort_values`, `sort_index`).
* Data cleaning and combining datasets (`merge`, `concat`).
