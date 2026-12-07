# Student Performance Data Analysis

## Overview
A beginner-friendly Python project to analyze student marks, clean data, calculate averages and grades, visualize performance, and summarize findings.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab.

## Files
- `Student_Performance_Data_Analysis.ipynb` — complete notebook
- `student_performance.csv` — raw sample dataset
- `cleaned_student_performance.csv` — generated after running the notebook
- `requirements.txt` — required libraries

## Run
1. Open Google Colab.
2. Upload the notebook and `student_performance.csv`.
3. Run cells from top to bottom.
4. Download the generated cleaned CSV.

## Cleaning decisions
The sample data has one exact duplicate, one missing mark, and one invalid mark (120). The duplicate is removed; marks outside 0–100 are treated as missing. Missing/invalid scores are not guessed. Each average uses the student's available valid marks.

## Grade scale
A+ 90–100; A 80–89.99; B 70–79.99; C 60–69.99; D below 60.

Note: This is a small sample dataset, so conclusions are illustrative rather than statistically generalizable.
