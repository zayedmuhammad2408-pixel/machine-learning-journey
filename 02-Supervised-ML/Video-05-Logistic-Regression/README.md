# Heart Disease Prediction Using Logistic Regression

## Project Overview
This project uses a Supervised Machine Learning algorithm called **Logistic Regression** to classify heart disease records into two target classes.

- `0` – Heart disease absent in the dataset.
- `1` – Heart disease present in the dataset.

This is an educational machine learning project.

## Dataset Information
- Dataset: Heart Disease Dataset (downloaded from Kaggle)
- Total records: 303
- Total columns: 14
- Input features: 13
- Target column: `target`

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Project Workflow
1. Imported the dataset using Pandas.
2. Explored the dataset.
3. Checked missing values and duplicate records.
4. Separated input features (`X`) and target (`y`).
5. Split the dataset into 80% training and 20% testing data.
6. Created and trained a Logistic Regression model.
7. Made predictions using testing data.
8. Evaluated the model using classification metrics.

## Model Details
- Algorithm: Logistic Regression
- Maximum iterations: 1000
- Train-test split: 80:20
- Random state: 42
- Stratification: Used to preserve target class proportions.

## Model Evaluation

| Metric | Score |
|---|---:|
| Accuracy | 80.33% |
| Precision | 76.92% |
| Recall | 90.91% |
| F1-score | 83.33% |

## Key Learnings
- Understanding classification problems.
- Separating independent and dependent variables.
- Understanding train-test split.
- Training a Logistic Regression model.
- Making predictions.
- Evaluating a model using accuracy, precision, recall and F1-score.

## Disclaimer
This project is created for educational purposes only. The model is not a clinically validated medical diagnostic tool and must not be used for real medical decisions.

## Author
Machine Learning Learning Journey
