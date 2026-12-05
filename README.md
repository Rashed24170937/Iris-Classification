# Iris Multi-Class Classification

Logistic Regression and Decision Tree on the Iris dataset (150 samples, 3 species), with an 80/20 stratified split and StandardScaler.

| Model | Accuracy | Precision | Recall | F1 | CV accuracy |
|---|---|---|---|---|---|
| Logistic Regression | 0.933 | 0.933 | 0.933 | 0.933 | 0.958 |
| Decision Tree | 0.967 | 0.970 | 0.967 | 0.967 | 0.958 |

The test difference is one flower, so the two models perform about the same.

The notebook includes pairplots, classification reports, confusion matrix heatmaps and decision boundaries. Open it in Google Colab and choose Run all.

Dataset: `Task_1_Required_Dataset_starter_file.csv` (keep it in the same folder as the notebook; in Colab, upload it first).
