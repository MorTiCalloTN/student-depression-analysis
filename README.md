# Student Depression Analysis

Individual project for the Data Analysis course (SZE). The whole analysis is in one Jupyter notebook that runs from top to bottom, with no manual Excel steps.

## Objective

Find out which background and lifestyle factors go together with depression among university students in a survey of 4,464 students, and how well they predict it.

1. Which background and lifestyle factors are associated with depression?
2. How well can depression be predicted without the self-reported health condition, and what changes when it is added?
3. Do depression rates differ between home divisions and family backgrounds once the other factors are taken into account?

All results are **associations in one survey**, not causes and not diagnoses. The data come from one self-reported online survey, so they do not describe all students.

## Data

| File | What it is |
| --- | --- |
| `data/raw/Student_Depression_Dataset.csv` | 4,464 students, 13 columns: gender, age, family background, relationship and marital status, living style, semester, CGPA, friend circle, self-reported health condition, monthly cost outside study, home division, depression (yes/no). Never edited by hand. |

Source: Student Depression Detection Dataset, Mendeley Data, version 2, DOI 10.17632/xn9cb5zpgg.2 (https://data.mendeley.com/datasets/xn9cb5zpgg/2). Survey collected with Google Forms. Licence: as stated on the dataset page. Accessed: November 2026.

## How to open the notebook

```bash
pip install -r requirements.txt
jupyter notebook notebooks/student_depression_analysis.ipynb
```

Then choose **Kernel > Restart & Run All**. To run it without opening it:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/student_depression_analysis.ipynb
```

## What is in the notebook

| Part | Content |
| --- | --- |
| Loading the data | `head`, `columns`, `info`, `describe`, missing values and duplicates |
| Data Preparation | clean text columns, target 0/1, health score, check suspicious values |
| Exercises 1-4 | percentages, bar plots, histograms, boxplots |
| Exercises 5-6 | scatter plots, Pearson correlations, chi-square tests |
| Exercises 7-8 | linear models for CGPA, predictability by subset |
| Exercises 9-11 | logistic regression for depression (without and with the health condition), predictability by subset |
| Conclusions and limitations | answers to the three questions, what the results cannot say |

## Report and presentation

The project report is in `report/` and the slides are in `presentation/`.

## Folder layout

```
student-depression-analysis/
  README.md
  requirements.txt
  data/raw/           original file, never edited
  notebooks/          the analysis notebook
  report/             project report
  presentation/       slides
```

## How I work with Git

- One branch per task, for example `feature/data-preparation` and `feature/models`, merged into `main` with a pull request.
- Small commits with clear messages.
- Only I edit the notebook; the raw data is never edited by hand.
