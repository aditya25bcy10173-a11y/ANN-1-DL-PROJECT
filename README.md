# ANN & Perceptron — Iris Species Classification

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=ANN+%26+Perceptron+%E2%80%94+Iris+Classification&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="ANN & Perceptron — Iris Classification banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/ANN-1-DL-PROJECT"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/ANN-1-DL-PROJECT?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/ANN-1-DL-PROJECT/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/ANN-1-DL-PROJECT?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/ANN-1-DL-PROJECT/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/ANN-1-DL-PROJECT?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A Jupyter notebook exploring a classical Perceptron and a feed-forward neural network for classifying Iris flower species from four numeric measurements.

<p align="center">
  <img src="https://img.shields.io/badge/Python-ML-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-modeling-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## Objective

Use the Iris dataset to practice exploratory data analysis, categorical-label encoding, feature scaling, train/test splitting, and multi-class classification.

## Workflow

```mermaid
flowchart TD
    A[Load iris.csv] --> B[Explore distributions and feature relationships]
    B --> C[Separate features and Species target]
    C --> D[Encode class labels]
    D --> E[Train/test split]
    E --> F[Standardize features]
    F --> G[Train Perceptron baseline]
    F --> H[Train Keras ANN]
    G --> I[Evaluate predictions]
    H --> I
```

## Models explored

**Perceptron baseline:** a scikit-learn Perceptron is fitted to the standardized four-feature input and evaluated with accuracy and a classification report.

**Feed-forward ANN**

```text
Input: 4 features
      |
Dense(16, ReLU)
      |
Dense(8, ReLU)
      |
Dense(3, Softmax)
      |
Iris species class
```

The notebook uses categorical targets, Adam optimization, categorical cross-entropy, and a validation split during training.

## Dataset

The notebook expects an `iris.csv` file with a `Species` column and an `Id` column. The four measurement columns are used as model features. Make sure the dataset file is available in the notebook's working directory before running it.

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/ANN-1-DL-PROJECT.git
cd ANN-1-DL-PROJECT
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
jupyter notebook ANN1.ipynb
```

## Reproducibility note

The notebook currently calls `fit_transform` separately on the training and test feature sets in its scaler section. For a sound evaluation, fit the scaler on the training set only and call `transform` on the test set. The README intentionally does not claim a final accuracy score.

## File

- `ANN1.ipynb` — EDA, preprocessing, Perceptron baseline, and ANN training.

## License

No license file was identified during this README refresh.