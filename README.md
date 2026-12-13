<div align="center">

# Breast Cancer Prediction

**Classifying tumours as benign or malignant with logistic regression, after a full exploratory data analysis.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Test accuracy](https://img.shields.io/badge/test%20accuracy-97.4%25-2ea44f?style=flat-square)

[Results](#results-at-a-glance) · [Dataset](#dataset) · [Method](#method) · [Figures](#figures) · [Run it](#run-it) · [Limitations](#known-limitations)

</div>

> **Educational project.** This model is a data-science exercise. It is not a medical device and must not be used for diagnosis.

A Jupyter notebook that takes a table of tumour measurements, explores it with charts, trains a logistic regression and reports how well it separates benign (`B`) from malignant (`M`) cases.

![Pair plot of five mean features, coloured by diagnosis](docs/figures/02-pairplot-mean-features.png)

**Stack:** Python · pandas · NumPy · scikit-learn · seaborn · Matplotlib · Jupyter

## Results at a glance

Evaluated on a held-out 20% test set of 114 samples:

| | |
|---|---|
| **Accuracy** | **97.4%** (111 of 114 correct) |
| **Benign (B)**: precision / recall / F1 | 0.97 / 0.99 / 0.98 (71 samples) |
| **Malignant (M)**: precision / recall / F1 | 0.98 / 0.95 / 0.96 (43 samples) |

| Confusion matrix | Predicted B | Predicted M |
|---|:---:|:---:|
| **Actual B** | 70 | 1 |
| **Actual M** | 2 | 41 |

These numbers are the output of the last cell of [`project-2.ipynb`](project-2.ipynb).

## Dataset

| | |
|---|---|
| Rows × columns | 569 × 33 |
| Target | `diagnosis`: **357 benign (B)** and **212 malignant (M)** |
| Features | Numeric measurements such as `radius_mean`, `texture_mean`, `perimeter_mean`, `smoothness_mean`, `compactness_mean` and `symmetry_mean` |

The data file is not stored in this repo. See [Run it](#run-it).

## Method

```mermaid
flowchart LR
    A["data.csv"] --> B["Inspect<br/>shape, types, nulls"] --> C["Explore<br/>class balance, pair plot,<br/>histograms, correlations"]
    C --> D["Split 80/20<br/>random_state=42"] --> E["Mean imputation<br/>+ standard scaling<br/>(fitted on train only)"]
    E --> F["Logistic regression"] --> G["Accuracy, confusion matrix,<br/>classification report"]
```

1. **Inspect:** shape, column types, summary statistics and a missing-value check.
2. **Explore:** class balance of `diagnosis`, a pair plot of five mean features, histograms of every feature and a correlation heatmap.
3. **Prepare:** an 80/20 train/test split, mean imputation for missing values and standard scaling. The imputer and scaler are fitted on the training set only, so nothing from the test set leaks into them.
4. **Model:** scikit-learn `LogisticRegression` with `random_state=42`.
5. **Evaluate:** accuracy, a confusion matrix and a per-class classification report.

## Figures

| Class balance | Correlation heatmap |
|---|---|
| ![Class balance](docs/figures/01-class-balance.png) | ![Correlation heatmap](docs/figures/04-correlation-heatmap.png) |

| Feature histograms |
|---|
| ![Histograms of every feature](docs/figures/03-feature-histograms.png) |

## Run it

The dataset is not stored in this repo. It needs a CSV named `data.csv` with a `diagnosis` column (`B` or `M`) and numeric feature columns.

```bash
git clone https://github.com/MacharlaNagamanojreddy/Breast-Cancer-Predication.git
cd Breast-Cancer-Predication
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook project-2.ipynb
```

In the notebook, change the `pd.read_csv(...)` path in the second code cell to where you saved `data.csv`. It currently points at a folder on the author's machine.

## Project structure

```text
Breast-Cancer-Predication/
├── project-2.ipynb      # EDA, preprocessing, model and evaluation
└── docs/figures/        # Charts exported from the notebook
```

## Known limitations

- **Small test set.** 114 samples from a single split, with no cross-validation, so the 97.4% figure has real uncertainty.
- **The `id` column is not dropped.** The notebook builds its features with `df.drop('diagnosis', axis=1)`, so the identifier column is passed to the model as a feature. It carries no medical information and should be removed.
- **No other models** are compared against logistic regression.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Macharla Naga Manoj Reddy.
