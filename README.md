<div align="center">

# Breast Cancer Prediction

**Classifying tumours as benign or malignant with logistic regression, after a full exploratory data analysis.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Accuracy](https://img.shields.io/badge/test%20accuracy-97.4%25-2ea44f?style=flat-square)

[Results](#results) · [Method](#method) · [Run it](#run-it)

</div>

> **Educational project.** This model is a data-science exercise. It is not a medical device and must not be used for diagnosis.

## Results

Evaluated on a held-out 20% test set (114 samples):

| Metric | Value |
|---|---|
| **Accuracy** | **97.4%** |
| Benign (B): precision / recall / F1 | 0.97 / 0.99 / 0.98 (71 samples) |
| Malignant (M): precision / recall / F1 | 0.98 / 0.95 / 0.96 (43 samples) |

Confusion matrix (rows are the actual class, columns the predicted class):

|  | Predicted B | Predicted M |
|---|:---:|:---:|
| **Actual B** | 70 | 1 |
| **Actual M** | 2 | 41 |

Only 3 of 114 test samples were misclassified.

## Method

1. **Inspect the data:** shape, types, summary statistics and a missing-value check.
2. **Explore:** class balance of `diagnosis`, a pair plot of five mean features (texture, perimeter, smoothness, compactness, symmetry), histograms of every feature and a correlation heatmap.
3. **Prepare:** an 80/20 train/test split (`random_state=42`), mean imputation for any missing values and standard scaling. The imputer and scaler are fitted on the training set only, so nothing leaks from the test set.
4. **Model:** scikit-learn `LogisticRegression`.
5. **Evaluate:** accuracy, confusion matrix and a per-class classification report.

## Run it

The dataset is not stored in this repo. It needs a CSV named `data.csv` with a `diagnosis` column (`B` or `M`) and numeric feature columns.

```bash
git clone https://github.com/MacharlaNagamanojreddy/Breast-Cancer-Predication.git
cd Breast-Cancer-Predication
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook project-2.ipynb
```

In the notebook, change the `pd.read_csv(...)` path in the second code cell to where you saved `data.csv`. It currently points at a folder on the author's machine.

## Files

| File | Purpose |
|---|---|
| [`project-2.ipynb`](project-2.ipynb) | The full analysis: EDA, preprocessing, model and evaluation |

## Ideas for next steps

- Compare against other classifiers (random forest, SVM) and cross-validate.
- Report recall for the malignant class first, since a missed malignancy costs the most.
- Put the preprocessing and model in a scikit-learn `Pipeline`.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)
