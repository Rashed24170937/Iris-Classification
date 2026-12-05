# Iris Multi-Class Classification

Classifying iris flowers into three species (*setosa*, *versicolor*, *virginica*) from four measurements, using Logistic Regression and a Decision Tree.

## Files
| File | Description |
|---|---|
| `Iris_Classification.ipynb` | Full analysis with outputs and plots |
| `Task_1_Required_Dataset_starter_file.csv` | Dataset: 150 flowers, 50 per species |
| `README.md` | Project summary |

## Features
`sepal_length`, `sepal_width`, `petal_length`, `petal_width` (cm). Target: `species`.

## Workflow
1. Load the data with Pandas
2. Explore it with a Seaborn pairplot
3. Stratified 80/20 train/test split
4. Scale features with `StandardScaler` inside a pipeline
5. Train Logistic Regression and Decision Tree (max depth 3)
6. Evaluate with accuracy, precision, recall, F1 and 5-fold cross-validation
7. Plot confusion matrix heatmaps and decision boundaries

## Results
| Model | Accuracy | Precision | Recall | F1 | CV accuracy |
|---|---|---|---|---|---|
| Logistic Regression | 0.933 | 0.933 | 0.933 | 0.933 | 0.958 |
| Decision Tree | 0.967 | 0.970 | 0.967 | 0.967 | 0.958 |

Precision, recall and F1 are macro averages.

## Observations
- *Setosa* is separated perfectly by both models.
- All errors are between *versicolor* and *virginica*, which overlap.
- The test accuracy gap is a single flower and cross-validation is tied, so neither model is clearly better.
- The dataset is small and clean, so real-world data would likely be harder.

## How to run
1. Open the notebook in Google Colab or Jupyter
2. Put the CSV in the same folder (in Colab, upload it in the Files panel)
3. Choose **Run all**

## Tools
Python, Pandas, NumPy, scikit-learn, Seaborn, Matplotlib

## Author
Rashed Al Hasan, Computer Science & Engineering undergraduate, 
Hangzhou Dianzi University

GitHub: https://github.com/Rashed24170937
