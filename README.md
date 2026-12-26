# Stroke Prediction with Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Built in 2023](https://img.shields.io/badge/built_in-2023-lightgrey?style=for-the-badge)

Four classification models, one per team member, that predict whether a person is likely to have a stroke from basic health and lifestyle data.

*SLIIT machine learning group assignment (SE4060), 2023. This is a fork of the [team repository](https://github.com/DimagiPerera/SE_4060_Project).*

> For learning only. This is not a medical tool.

## Features

- Four models trained on the same public dataset, so their results can be compared
- Class balancing for rare stroke cases
- Accuracy, precision, recall and confusion matrices, with saved HTML copies of the notebooks

## Dataset

`healthcare-dataset.csv` is the public [stroke prediction dataset](https://www.kaggle.com/code/a7medev/stroke-prediction-gdsc-final-project/input?select=healthcare-dataset-stroke-data.csv) from Kaggle, with 5,110 records. Its fields include age, gender, hypertension, heart disease, average glucose level, BMI, work type and smoking status.

Older people account for most of the stroke cases in the data. Stroke cases also have a second, smaller group with high glucose levels.

| Age | Average glucose level |
|---|---|
| ![Density of stroke and non-stroke records by age](docs/images/stroke-by-age.png) | ![Density of stroke and non-stroke records by average glucose level](docs/images/stroke-by-glucose.png) |

## Method

1. Explore the data with charts.
2. Fill missing BMI values with the median, and turn categories into numeric columns.
3. Scale age, glucose level and BMI.
4. Balance the two classes with SMOTENC, because stroke cases are rare.
5. Split 70/30 into training and test sets, train the model and evaluate it.

## Results

Taken from the saved notebook outputs:

| Model | Notebook | Accuracy | Stroke precision | Stroke recall |
|---|---|---|---|---|
| **Random forest** | `Random_Forest_Tree.ipynb` | **0.95** | 0.93 | 0.96 |
| Support vector machine | `Support_Vector_Machine.ipynb` | 0.90 | 0.86 | 0.94 |
| Gradient boosting | `Gradient_Boosting_Classifier-2.ipynb` | 0.87 | 0.84 | 0.91 |
| Logistic regression | `Logistic_Regression.ipynb` | 0.82 | 0.81 | 0.85 |

Random forest results on the 2,916 test records:

| | Predicted no stroke | Predicted stroke |
|---|---:|---:|
| **No stroke** | 1,374 | 101 |
| **Stroke** | 53 | 1,388 |

![Random forest confusion matrix from the notebook](docs/images/random-forest-confusion-matrix.png)

The axis titles in the notebook image are swapped: its rows are the actual values and its columns are the predictions, as in the table above.

**How to read these scores:** the data was balanced before it was split, so the test set also contains synthetic records. Expect lower scores on real, unbalanced data. A fairer test would split first and balance only the training set.

## Tech stack

Python · Jupyter · pandas · scikit-learn · imbalanced-learn · XGBoost · Matplotlib · seaborn

## Project structure

```text
random-forest/           Notebook, HTML copy and result screenshots
support-vector-machine/
gradient-boosting/
logistic-regression/
healthcare-dataset.csv   Dataset
```

## Getting started

You need Python 3.9 or newer.

```bash
pip install "pandas<3" matplotlib seaborn scikit-learn imbalanced-learn xgboost jinja2 notebook
jupyter notebook
```

Open any of the four notebooks and run all cells. Each one expects `healthcare-dataset.csv` in its own folder, so copy it there from the main folder if it is missing. To see the results without running anything, open the HTML copies.

## Team

| Member | Model |
|---|---|
| Pulasthi Tharaka | Random forest |
| Ishan Nadeera | Support vector machine |
| Hirosh Koshila | Gradient boosting |
| Dimagi Perera | Logistic regression |
