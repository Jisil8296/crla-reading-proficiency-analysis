
# Exploring Grade 1–3 Reading Proficiency Across Selected Philippine Public Schools

## Project Overview

This project analyzes Grade 1–3 reading proficiency across selected Philippine public schools using the CRLA Reading Levels dataset for School Year 2025–2026.

The study aims to examine differences in reading proficiency across regions and assessment languages and determine whether selected school information can help predict reading proficiency.

## Research Questions

1. How does the proportion of Grade 1–3 learners reading at grade level vary across the five regions?
2. Is assessment language associated with differences in reading proficiency?
3. Can school region, assessment language, and number of learners assessed help predict a school's at-grade-level reading share?

## Dataset Information

- Dataset: CRLA Reading Levels, SY 2025–2026
- Source: NASH Reviewer / DepEd assessment records
- Number of rows: 6,121
- Number of columns: 33
- Unit of analysis: One assessed public elementary school
- Prediction target: `crla_at_grade_share`

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

## Data Preparation

The dataset was checked for missing values and duplicate records.

- 24 missing cells were identified.
- No duplicate rows were found.
- All 6,121 school records were retained.
- Missing supplementary information was not replaced with invented values.

## Analysis Performed

- Descriptive statistics
- Reading proficiency comparison by region
- Reading proficiency comparison by assessment language
- Kruskal–Wallis statistical test
- Random Forest regression model
- Baseline model comparison
- Correlation analysis
- Outlier detection using the IQR method

## Project Files

- `crla_2025_outcomes.csv.gz` – Original dataset
- `crla_cleaned.csv` – Cleaned dataset
- `CRLA_Analysis.ipynb` – Data analysis notebook
- `requirements.txt` – Required Python libraries

## How to Run

1. Install Python.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open `CRLA_Analysis.ipynb` in VS Code.
4. Select a Python kernel.
5. Run the notebook cells from top to bottom.

## Limitations

The dataset covers selected schools and does not represent every public school in the Philippines. Some assessment-language groups have fewer schools than others. The prediction model also did not outperform the baseline model.

## Acknowledgment

Dataset source: NASH Reviewer, CRLA Reading Levels, School Year 2025–2026.

This project was prepared for the course Introduction to Data Analysis.
