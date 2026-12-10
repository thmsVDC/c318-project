
# Credit Risk Classification

A machine learning project for credit risk classification using decision trees and historical financial data.

## Overview

This project investigates how historical credit data can support the identification of high-risk credit applications.

Developed as part of the C318 — Machine Learning Fundamentals course at the National Institute of Telecommunications (Inatel), the project implements a reproducible binary classification pipeline and evaluates its performance against a baseline classifier.

The main objective is to identify potentially risky credit applications while considering the trade-off between detecting bad credit and incorrectly rejecting good credit.

## Objectives

- Analyze historical credit data.
- Develop a supervised binary classification model.
- Implement a reproducible machine learning pipeline.
- Compare a decision tree against a majority-class baseline.
- Evaluate classification errors and their potential business implications.
- Provide an interactive interface for credit risk prediction.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Machine learning | scikit-learn |
| Model | Decision Tree |
| Model persistence | joblib |
| Interface | Command-line interface |

## Dataset

The project uses the [South German Credit dataset](https://archive.ics.uci.edu/dataset/573/south+german+credit), available through the UCI Machine Learning Repository.

| Property | Value |
| --- | --- |
| Total samples | 1,000 |
| Input features | 20 |
| Good credit samples | 700 |
| Bad credit samples | 300 |
| Historical period | 1973–1975 |
| Task | Binary classification |
| Dataset license | CC BY 4.0 |

The target variable, `kredit`, represents the credit classification:

- `0`: Bad credit.
- `1`: Good credit.

The dataset includes information related to financial status, credit history, employment, credit duration, housing, savings, and personal characteristics.

The original dataset and its attribute dictionary are preserved in the `data/` directory.

See [data/codetable.txt](data/codetable.txt) for the complete attribute definitions.

### Dataset Considerations

The dataset is historically dated, and bad credit cases were oversampled. Its class distribution does not necessarily represent modern credit applicants.

Monetary values were recorded using historical German marks and transformed. They should not be interpreted as current monetary amounts.

## Methodology

The project follows a supervised machine learning workflow, from data exploration to model evaluation.

```mermaid
flowchart TD
    A[South German Credit Dataset] --> B[Exploratory Data Analysis]
    B --> C[Stratified Train-Test Split]
    C --> D[Training Set]
    C --> E[Test Set]
    D --> F[One-Hot Encoding]
    F --> G[Decision Tree]
    D --> H[Baseline Classifier]
    G --> I[Evaluation]
    H --> I
    E --> I
    I --> J[Metrics and Visualizations]
    I --> K[Interactive Prediction]
```

### Exploratory Data Analysis

The initial analysis includes:

- Dataset dimensions.
- Class distribution.
- Missing values.
- Duplicate records.
- Descriptive statistics.
- Age distribution.
- Credit duration distribution.

The initial execution identified no missing values or duplicate records.

Because the dataset contains 70% good credit and 30% bad credit samples, accuracy alone is insufficient to evaluate model performance.

### Data Preprocessing

Categorical features are transformed using one-hot encoding.

Preprocessing is integrated into a scikit-learn pipeline and fitted exclusively on the training data to prevent data leakage.

All 20 input features are included in the current implementation.

### Train-Test Split

| Parameter | Value |
| --- | --- |
| Training set | 80% |
| Test set | 20% |
| Training samples | 800 |
| Test samples | 200 |
| Random seed | 42 |
| Stratification | Enabled |

The test set is reserved for final evaluation.

### Decision Tree

The classification model uses a decision tree with the following configuration:

| Parameter | Value |
| --- | --- |
| Maximum depth | 5 |
| Minimum samples per leaf | 10 |

These parameters were selected as initial experimental settings rather than optimized through hyperparameter tuning.

### Baseline Classifier

The decision tree is compared against a baseline classifier that always predicts the majority class: good credit.

This comparison provides a simple reference for evaluating whether the model learns meaningful patterns beyond the dataset's class distribution.

## Evaluation Metrics

The following metrics are used to evaluate the model:

| Metric | Purpose |
| --- | --- |
| Accuracy | Overall proportion of correct predictions |
| Balanced accuracy | Average recall across both classes |
| Precision | Reliability of bad credit predictions |
| Recall | Ability to identify actual bad credit cases |
| F1-score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between classes |
| Confusion matrix | Distribution of correct and incorrect predictions |

Precision, recall, F1-score, and ROC-AUC are evaluated with bad credit as the positive class.

## Results

The following results were obtained using the initial train-test split with random seed 42.

The test set contains 60 bad credit samples and 140 good credit samples.

| Metric | Decision Tree | Baseline |
| --- | ---: | ---: |
| Accuracy | 74.0% | 70.0% |
| Balanced accuracy | 65.2% | 50.0% |
| Precision (bad credit) | 59.1% | 0.0% |
| Recall (bad credit) | 43.3% | 0.0% |
| F1-score (bad credit) | 50.0% | 0.0% |
| ROC-AUC | 0.760 | 0.500 |
| Bad credit predicted as good | 34 | 60 |

The baseline never predicts bad credit. Undefined precision and F1-score values are reported as zero according to the evaluation configuration.

### Confusion Matrix

| Actual / Predicted | Bad Credit | Good Credit |
| --- | ---: | ---: |
| Bad Credit | 26 | 34 |
| Good Credit | 18 | 122 |

### Results Interpretation

Compared with the baseline, the decision tree achieved:

- A 4.0 percentage point increase in accuracy.
- A 15.2 percentage point increase in balanced accuracy.
- Identification of 26 additional bad credit cases.

However, the model incorrectly classified 34 bad credit cases as good and 18 good credit cases as bad.

The results indicate that the model has predictive capability under the evaluated conditions, although its ability to detect bad credit remains limited.

These findings represent a single experimental split and do not establish general superiority across different datasets or sampling conditions.

## Business Perspective

Credit risk classification involves two important types of errors.

| Error | Potential Business Impact |
| --- | --- |
| Bad credit classified as good | Potential exposure to repayment risk |
| Good credit classified as bad | Potential loss of business opportunities |

The model reduces the number of unidentified bad credit cases compared with the baseline, but introduces incorrect classifications of good credit applicants.

These results represent simulated business indicators rather than actual financial outcomes.

No financial loss estimates or real credit approval policies were implemented.

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/credit-risk-classification.git
cd credit-risk-classification
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux and macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Run the Experiment

```bash
python main.py
```

The application loads the dataset, performs exploratory analysis, trains the model, evaluates its performance, and generates experimental results.

### Interactive Prediction

To enter credit information and obtain a prediction:

```bash
python main.py --predict
```

Alternatively:

```bash
python main.py --simular
```

The interface displays attribute names and available options in Portuguese, following the original dataset dictionary.

Press Enter to use the suggested median value or type `sair` to exit.

The suggested values are intended for demonstration purposes and should not be interpreted as an actual credit assessment.

## Generated Results

The experiment generates the following artifacts in the `results/` directory:

| File | Description |
| --- | --- |
| `metrics.json` | Decision tree and baseline evaluation metrics |
| `data_summary.json` | Dataset statistics and descriptive analysis |
| `analise_exploratoria.png` | Exploratory data analysis visualizations |
| `matriz_confusao.png` | Confusion matrix visualization |
| `model.joblib` | Trained machine learning pipeline |

The saved model includes both preprocessing and classification components.

## Project Structure

```text
credit-risk-classification/
├── data/
│   ├── SouthGermanCredit.asc
│   └── codetable.txt
├── results/
├── main.py
├── model.py
├── terminal.py
├── requirements.txt
└── README.md
```

| Component | Responsibility |
| --- | --- |
| `main.py` | Dataset loading, evaluation, visualizations, and application execution |
| `model.py` | Data splitting, preprocessing, and model training |
| `terminal.py` | Interactive prediction interface |
| `data/` | Original dataset and attribute dictionary |
| `results/` | Generated experimental artifacts |

## Reproducibility

The experimental workflow includes:

- Fixed random seed.
- Stratified train-test splitting.
- Training-only preprocessing.
- Explicit model parameters.
- Baseline comparison.
- Structured metric storage.
- Model serialization.

Future model adjustments should be evaluated using validation or cross-validation within the training set rather than the reserved test set.

## Limitations

- Small and historically dated dataset.
- Class imbalance and oversampling of bad credit cases.
- No external or temporal validation.
- No hyperparameter optimization.
- No feature selection or feature importance analysis.
- No formal fairness evaluation.
- No statistical significance tests or uncertainty estimates.
- No real-world financial cost estimation.

Personal attributes such as age, sex, marital status, and foreign worker status require careful consideration due to potential fairness and discrimination concerns.

This project is intended for academic and experimental purposes and should not be used as a production credit approval system.

## Future Improvements

- Evaluate alternative classification algorithms.
- Investigate class weighting and balancing strategies.
- Perform cross-validation and hyperparameter optimization.
- Evaluate alternative classification thresholds.
- Investigate feature importance.
- Conduct fairness and bias assessments.
- Validate the model using more recent and representative datasets.

## Academic Context

- Institution: National Institute of Telecommunications (Inatel)
- Course: C318 — Machine Learning Fundamentals
- Focus: Supervised learning, classification, data analysis, and model evaluation

## Contributors

- Felipe Santos de Souza
- João Marcos Cassemiro Delfino
- Pedro Vilas Boas Vasconcelos
- Thomas Victor Dias Carvalho

## References

- [South German Credit — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/573/south+german+credit)
- [South German Credit — Dataset DOI](https://doi.org/10.24432/C5QG88)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Original Dataset Attribute Dictionary](data/codetable.txt)

## Dataset License

The South German Credit dataset is distributed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

South German Credit [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5QG88.
