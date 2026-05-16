# Analysis of Salary Data

A linear regression project that explores what drives salary using employee data on age, gender, education level, job title, and years of experience.

## Project files

* `Salary_Prediction.ipynb` — Jupyter notebook with the full analysis (descriptive stats, regression, interpretation).
* `salary_data.csv` — the dataset (375 rows, 6 columns).
* `Salary_Analysis_Report.pptx` — final slide deck summarizing the results.

## What the notebook covers

**Part I — Descriptive Statistics**
Loads the data, checks for missing values (2 per column, dropped), looks at education counts, and reviews the salary distribution.

**Part II — Regression**
Compares average salary by gender, education, and years of experience. Creates boolean flags for job title keywords (director, junior, senior, manager, analyst, engineer), a male flag, and dummies for Master's and PhD. Fits a linear regression with statsmodels using all features.

**Part III — Interpret Results**
Drops features that are not statistically significant (is_junior, is_analyst, is_engineer) and refits a reduced model. Interprets coefficients, builds a sample prediction, computes a residual, and evaluates fit with R squared and diagnostic plots.

## Key findings

* The reduced model explains about **91.4%** of the variation in salary (R squared = 0.914).
* Each extra year of experience adds about **$5,104** to expected salary (95% CI $4,756 to $5,453).
* Holding everything else constant, a **PhD** earns about **$23,081** more than a Bachelor's (95% CI $17,652 to $28,510).
* A **senior** title adds about **$14,446**, a **director** title adds about **$24,981**, and being **male** is associated with about **$7,630** more in salary.

## How to run

1. Install the requirements:

   ```bash
   pip install -r REQ.TXT
   ```

2. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook Salary_Prediction.ipynb
   ```

3. Run all cells from top to bottom.

## Tools used

Python, pandas, numpy, matplotlib, statsmodels, Jupyter.
