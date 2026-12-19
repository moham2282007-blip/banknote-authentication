# Banknote Authentication: Logistic Regression vs Naive Bayes

AI course project (CSB2104), Badr University in Assiut.

**Team members:** Mohamed Mahmoud Gad El-Rab, Mohamed Alaa El-Din Abdel-Daim

## Goal
Decide whether a banknote is genuine (0) or forged (1) from four numbers extracted from its image (variance, skewness, curtosis, entropy).

## Dataset
`Banknote_Authentication.csv`: 1,372 rows, 5 columns, no missing values, 24 duplicate rows. Classes: 762 genuine, 610 forged.

## Method
1. Load and explore the data
2. Split 80% train / 20% test (stratified, `random_state=42`)
3. Standardize the features (scaler fitted on the training set only)
4. Train Logistic Regression and Gaussian Naive Bayes
5. Evaluate on the test set: accuracy, precision, recall, F1, confusion matrix

## Results (test set, 275 banknotes)
| Model | Accuracy |
|---|---|
| Logistic Regression | 97.1% |
| Naive Bayes | 85.8% |

Logistic Regression missed no forged note (recall 1.00 on the forged class).

## Files
- `Banknote_Authentication_Project.ipynb`: the full notebook with outputs
- `Banknote_Authentication.csv`: the dataset
- `Report.pdf`: the final report (add the exported PDF here)

## How to run
Open the notebook in Jupyter or Google Colab and run all cells. In Colab, upload `Banknote_Authentication.csv` when asked.
