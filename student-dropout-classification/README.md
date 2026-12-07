# Identifying students at risk of dropout after their first semester

This project uses records from 4,424 students in Portugal to predict three outcomes from information available by the end of semester one: Dropout, Enrolled and Graduate.

[Explore the notebook](Task2_Classification.ipynb) or [read the Task 2 report](Task2_Report.pdf).

The decision tree achieved 68.93% accuracy and a macro F1 of 0.6332 on the held-out split. It identified 175 of the 284 students who later dropped out. The notebook compares this result with KNN and ensemble models, examines differences in dropout recall by gender, and tests how much later semester data would change the result.

## Running the notebook

Install Jupyter, pandas, openpyxl, NumPy, Matplotlib, seaborn, scikit-learn (1.2 or later) and imbalanced-learn. Launch Jupyter from this directory. The opening comparison reads three datasets. Download and extract them so these paths exist relative to the notebook:

| Dataset | Expected file |
| --- | --- |
| UCI Dry Bean Dataset | `dry+bean+dataset/DryBeanDataset/Dry_Bean_Dataset.xlsx` |
| UCI Predict Students’ Dropout and Academic Success | `predict+students+dropout+and+academic+success/data.csv` |
| Customer Personality Analysis | `Marketing/marketing_campaign.csv` |

The notebook includes saved outputs for reading without the datasets.
