# Real-World Dataset Analysis Project

**Yuva Intern – Data Analyst Internship, Task 3** · Author: Manaswi Deshmukh

Exploratory analysis of the **Breast Cancer Wisconsin (Diagnostic)** dataset (UCI Machine Learning Repository, 569 samples) to find which cell-nucleus measurements best separate malignant from benign tumours.

## What is covered
1. Dataset selection and context
2. Exploration: structure, data types, missing values, duplicates, class balance
3. Cleaning and preprocessing: column names, types, consistency checks, IQR outlier analysis
4. EDA with Pandas, NumPy and SciPy: group comparison, Mann-Whitney U tests, correlations
5. Six visualisations: bar chart, histograms, box plots, scatter plot, line chart, heatmap
6. Insights, conclusions, recommendations, and a quick logistic-regression check (about 93% CV accuracy)

## Key findings
- Data is clean: 0 missing values, 0 duplicates.
- Malignant tumours have about 3.5x higher concavity, 3.4x higher concave points, 2.1x larger area.
- 9 of 10 mean features differ significantly between groups; fractal dimension does not.
- Radius, perimeter and area are near-duplicates (r ≥ 0.99).

## Files
| File | Description |
|---|---|
| `real_world_dataset_analysis.ipynb` | Full notebook with code, outputs and written interpretation |
| `figures/` | The six charts as PNG |
| `Task3_Real_World_Dataset_Analysis_Report.docx` | Written report |

## How to run
```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn jupyter
jupyter notebook real_world_dataset_analysis.ipynb
```
The dataset ships with scikit-learn, so no download is needed.

*For learning purposes only. Not for medical decisions.*
