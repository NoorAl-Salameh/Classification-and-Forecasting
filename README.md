# Classification and Forecasting

**Machine Learning and Neural Networks (1905370)**, First Semester 2026–2027
Department of Artificial Intelligence, King Abdullah II School of Information Technology, The University of Jordan  
**Instructor:** Prof. Ali Rodan  
**Team number:** [to be completed]

## Team

| Member | Student ID | Part |
|---|---|---|
| Ghina Al-Matar (team leader, classification leader) | 2240172 | Classification |
| Lina AL-Etaiwi | 2240545 | Classification |
| Nadia Nael Aladwan | 0244283 | Classification |
| Nour AlSalameh | 0245233 | Forecasting |
| Joud Al Rahahleh | 2240104 | Forecasting |

## Overview

This project solves two problems and compares every model against a simple baseline.

- **Classification:** is an astronomical object a galaxy, a star or a quasar?
- **Forecasting:** what will the temperature in Amman be in the next hour, given the previous k hours?

## Contents

```
MLNN_Project_Team<number>/
├── README.md
├── code/
│   ├── MLNN_Project_TaskA_TaskB.ipynb   (all code, outputs and commentary)
│   ├── star_classification.csv          (classification data)
│   └── amman_hourly.csv                 (forecasting data)
├── report/
│   ├── MLNN_Project_Report.docx
│   └── Contribution_Statement.docx
├── slides/
│   └── MLNN_Project_Slides.pptx
└── progress_notes/
    ├── Phase2_Progress_Note.docx
    └── Phase3_Progress_Note.docx
```

The notebook has two parts, **classification** first and **forecasting** second. Each part ends with a model comparison dashboard (score, training time, prediction time and key findings) and a written analysis.

## Requirements

Python 3 with Jupyter, numpy, pandas, matplotlib and scikit-learn. No other machine learning libraries are used. Our classification results were obtained with scikit-learn 1.6.1, numpy 2.1.3 and pandas 2.2.3.

```bash
pip install notebook numpy==2.1.3 pandas==2.2.3 matplotlib scikit-learn==1.6.1
```

## Data

Both data files are in the `code` folder. If you download them again, keep the exact file names.

### `star_classification.csv` (classification)

- **Source:** [Stellar Classification Dataset, SDSS17](https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17) (Kaggle)
- **Size:** 100,000 observations, of which we use a stratified sample of 50,000
- **Target:** `class` (GALAXY, STAR or QSO)

### `amman_hourly.csv` (forecasting)

- **Source:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) (ERA5 reanalysis, licence CC BY 4.0)
- **Download:** [direct CSV link](https://archive-api.open-meteo.com/v1/archive?latitude=31.95&longitude=35.93&start_date=2020-01-01&end_date=2024-12-31&hourly=temperature_2m&timezone=GMT&format=csv) (save it as `amman_hourly.csv`)
- **Location:** Amman (latitude 31.95079, longitude 35.891567, elevation 811 m)
- **Period:** 1 January 2020 to 31 December 2024, hourly, GMT
- **Variable:** air temperature at 2 metres, `temperature_2m` (°C)
- **Size:** 43,848 observations

## How to run

1. Extract the ZIP file.
2. Install the required packages (see above).
3. Open a terminal in the `code` folder and run `jupyter notebook`.
4. Open `MLNN_Project_TaskA_TaskB.ipynb`.
5. Select **Kernel**, then **Restart & Run All**.

The hyperparameter searches in the classification part are the slowest step. Running time depends on the computer.

## Method

### Classification

- **Preparation:** ID columns are removed, the placeholder value −9999 is treated as missing, and four colour features are added (12 features in total).
- **Split:** 80% training and 20% test, stratified by class. Median filling and standardisation are fitted on the training data, inside a pipeline.
- **Models:** majority-class baseline, logistic regression, MLP, SVM (linear and RBF kernels), bagging and AdaBoost.
- **Tuning:** grid search with five-fold cross-validation on the training data.

| Model | Values tried |
|---|---|
| MLP | hidden layers (64, 32) and (128, 64); alpha 0.0001 and 0.01 |
| SVM (RBF) | C 1, 10 and 100; gamma 0.01, 0.1 and 0.5 |
| AdaBoost | tree depth 1 and 3; 100 and 200 trees; learning rate 0.5 and 1.0 |

The final model is selected by cross-validated macro F1. The test set was also used to report our first models, but it played no part in tuning or model selection.

### Forecasting

- **Split:** in time order, 70% training, 15% validation and 15% test, with no shuffling.
- **Scaling:** fitted on the training part only.
- **Models:** naive baseline (next value = last value), linear regression and MLP.
- **Tuning:** window sizes of 24 and 48 hours, and MLP layers of (64, 32) and (128, 64), chosen by validation RMSE.

The test set was also used to report our first models (24-hour window), but the final choices were made on the validation set only.

## Main results

### Classification (test set)

| Model | Accuracy | Macro F1 |
|---|---|---|
| **Bagging** | **0.978** | **0.975** |
| AdaBoost (tuned) | 0.974 | 0.969 |
| MLP (tuned) | 0.970 | 0.966 |
| SVM (tuned, RBF) | 0.968 | 0.963 |
| SVM (linear kernel) | 0.959 | 0.952 |
| Logistic regression | 0.955 | 0.949 |
| Majority-class baseline | 0.594 | 0.249 |

Bagging performed best. It depends strongly on redshift: without this feature, its cross-validated macro F1 falls from 0.975 to 0.851.

### Forecasting (test set)

| Model | Window | RMSE (°C) | MAE (°C) | R² |
|---|---|---|---|---|
| **Linear regression** | 48 h | **0.460** | 0.314 | 0.996 |
| MLP (64, 32) | 48 h | 0.492 | 0.357 | 0.995 |
| Naive baseline | last value | 1.080 | 0.866 | 0.977 |

Linear regression performed best and reduced the test RMSE by about 57% compared with the naive baseline.

## Reproducibility

Random seeds are fixed with `random_state=0`. Scores may differ slightly with other library versions or hardware, and measured times will differ between computers.
