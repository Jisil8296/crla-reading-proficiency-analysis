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

The dataset was checked for missing values, duplicate records, and data consistency.

- 24 missing cells were identified in three columns: `region_const`, `enrol_g1to3_2025`, and `sector_2025`.
- No duplicate rows or duplicate school IDs were found.
- All 6,121 school records were retained.
- Missing supplementary information was not replaced with invented values.
- The prepared dataset was saved as `crla_cleaned.csv`.

## Analysis Performed

- Descriptive statistics
- Reading proficiency comparison by region
- Reading proficiency comparison by assessment language
- Kruskal–Wallis statistical test
- Random Forest regression model
- Baseline model comparison
- Correlation analysis
- Outlier detection using the IQR method

## Key Findings

- **Regional Comparison:** Region III had the highest pooled at-grade-level reading share at 18.40%, while Region VIII had the lowest at 12.69%.
- **Assessment Language Comparison:** Among the six language groups with at least 50 schools, Kapampangan had the highest at-grade-level share at 19.39%, while Waray had the lowest at 11.95%.
- **Statistical Test:** The Kruskal–Wallis test showed a statistically significant difference among the six assessment language groups (H = 190.7985, p < 0.001).
- **Prediction Model:** The Random Forest model obtained an RMSE of 0.1410, while the baseline model obtained 0.1308. The Random Forest did not outperform the baseline model.

## Project Files

- `crla_2025_outcomes.csv.gz` – Original dataset
- `crla_cleaned.csv` – Cleaned dataset
- `CRLA_Analysis.ipynb` – Data analysis notebook
- `requirements.txt` – Required Python libraries

## How to Run

1. Install Python.
2. Open the project folder in VS Code.
3. Install the required libraries using the terminal:

   `pip install -r requirements.txt`

4. Open `CRLA_Analysis.ipynb`.
5. Select a Python kernel.
6. Run the notebook cells from top to bottom.

## Limitations

The dataset covers selected schools and does not represent every public school in the Philippines. Some assessment-language groups have fewer schools than others. The findings show patterns and differences but do not establish cause and effect.

The prediction model also did not outperform the baseline model, which suggests that the available features may not be sufficient for accurate prediction.

## AI Assistance Disclosure

AI tools were used to assist with understanding Python code, troubleshooting, and improving explanations during the project. The group reviewed, tested, and interpreted the code and results used in the analysis.

## Acknowledgment

Dataset source: NASH Reviewer, CRLA Reading Levels, School Year 2025–2026.

This project was prepared for the course Introduction to Data Analysis.