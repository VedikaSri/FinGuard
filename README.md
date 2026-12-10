# FinGuard
### Intelligent Fraud Detection and Transaction Risk Analytics Platform

FinGuard is an end-to-end machine learning project focused on detecting potentially fraudulent financial transactions through behavioral feature engineering, supervised learning, anomaly detection, and transaction risk analysis.

The project aims to develop a data-driven fraud detection platform that combines machine learning, database integration, model explainability, and MLOps practices to support transaction monitoring and fraud investigation.

Currently, the project focuses on building a reliable machine learning pipeline using the PaySim synthetic financial transaction dataset, with plans to extend it into a deployable fraud analytics platform.

---

## 1. Problem Statement

Financial fraud detection is a challenging classification problem because fraudulent transactions represent only a very small proportion of total financial activity.

Traditional accuracy-based evaluation can be misleading in highly imbalanced datasets. A model may achieve high accuracy while failing to identify fraudulent transactions.

FinGuard AI addresses this challenge by exploring machine learning approaches that can identify suspicious transaction patterns while balancing fraud detection performance and false-positive rates.

## 2. Project Objectives

- Analyze financial transaction patterns and identify potential indicators of fraud.
- Perform data validation and quality checks on transaction data.
- Develop behavioral features using transaction and account history.
- Build and evaluate machine learning models for fraud classification.
- Explore supervised and unsupervised anomaly detection techniques.
- Implement explainability to understand model predictions.
- Integrate transaction data and prediction results with PostgreSQL.
- Develop an API-based backend and an interactive monitoring dashboard.
- Establish an MLOps workflow for experiment tracking, model evaluation, and monitoring.
- Explore cloud deployment using AWS.

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Database | PostgreSQL, SQL |
| Model Persistence | Joblib |
| Experiment Tracking | MLflow (planned) |
| Explainable AI | SHAP (planned) |
| Model Monitoring | Evidently AI (planned) |
| Backend | FastAPI, Pydantic (planned) |
| Testing | Pytest (planned) |
| Frontend | React / Next.js, Tailwind CSS (planned) |
| Containerization | Docker (planned) |
| CI/CD | GitHub Actions (planned) |
| Cloud | AWS (planned) |

## 4. Dataset

**PaySim — Synthetic Financial Dataset for Fraud Detection**

Dataset source: https://www.kaggle.com/datasets/ealaxi/paysim1

PaySim is a synthetic financial transaction dataset designed to simulate mobile money transactions.

The dataset contains approximately:

- 6.36 million transactions.
- 11 original columns.
- 8,213 fraudulent transactions.
- 6,354,407 legitimate transactions.

### Target Variable

| Value | Description |
|---|---|
| `0` | Legitimate transaction |
| `1` | Fraudulent transaction |

The dataset has a highly imbalanced target distribution, with fraudulent transactions representing approximately 0.129% of all records.

This makes precision, recall, F1-score, and Precision-Recall AUC particularly important evaluation metrics.

The original dataset is not included in this repository. Download it from Kaggle and place the CSV file inside `data/raw/`.

## 5. Project Workflow

The project is organized into separate Jupyter notebooks to maintain a structured and reproducible development process.

| Notebook | Description | Status |
|---|---|---|
| 01 | Data Collection and Exploratory Data Analysis | Completed |
| 02 | Behavioral Feature Engineering | Completed |
| 03 | Data Validation and PostgreSQL Integration | Completed |
| 04 | Logistic Regression Baseline | Completed |
| 05 | XGBoost Fraud Detection | Planned |
| 06 | Isolation Forest Anomaly Detection | Planned |
| 07 | Hybrid Risk Scoring and SHAP Explainability | Planned |

### Notebook 01 — Data Collection and Exploratory Data Analysis

- Loaded and examined the PaySim dataset.
- Analyzed transaction distributions and fraud patterns.
- Investigated missing values and exact duplicate records.
- Examined class imbalance.
- Studied transaction types, transaction amounts, and sender/receiver balance behavior.
- Analyzed fraud distribution across simulation steps.

**Key observation:** Fraudulent transactions represent only a small fraction of the dataset, making class imbalance a major consideration for model development.

### Notebook 02 — Behavioral Feature Engineering

Developed candidate features across four major categories.

**Transaction Context**
- Merchant destination indicator.
- Transaction amount relative to sender's previous balance.
- Zero sender balance indicator.

**Balance Behavior**
- Sender balance change.
- Receiver balance change.
- Direction-aware sender balance reconciliation error.
- Direction-aware receiver balance reconciliation error.
- Absolute balance reconciliation errors.

**Sender Historical Behavior**
- Previous transaction count.
- Previous transaction amount total.
- Previous average transaction amount.
- Previous unique recipients.
- Time since the sender's previous active simulation step.

**Spending Deviation**
- Current transaction amount compared with the sender's historical average.
- Current transaction amount relative to the sender's historical average.

**Balance reconciliation correction**

The balance reconciliation formulas account for transaction direction, including the special behavior of `CASH_IN` transactions.

For `CASH_IN`, the sender gains the transaction amount while the receiver loses it. This direction-aware calculation avoids applying an incorrect transfer assumption to every transaction type.

Historical features are calculated using prior simulation steps to avoid using future transaction information.

The engineered dataset is saved as:

`data/processed/finguard_features.csv.gz`

### Notebook 03 — Data Validation and PostgreSQL Integration

- Implemented transaction data validation checks.
- Evaluated missing values, invalid amounts, transaction types, and fraud labels.
- Created simulated data-quality test cases.
- Integrated Python with PostgreSQL using SQLAlchemy and Psycopg.
- Loaded transaction and engineered feature data into PostgreSQL.
- Performed SQL-based data-quality checks.
- Generated validation and reporting outputs.

The PostgreSQL database used in the project is:

`finguard_db`

### Notebook 04 — Logistic Regression Baseline

Established the initial supervised machine learning baseline using Logistic Regression.

This experiment provides a reference point for evaluating more advanced fraud detection models.

The trained model is saved as:

`models/exp01_logistic_regression.joblib`

Validation results are stored in:

`reports/exp01_validation.csv`

## 6. Exploratory Data Analysis — Key Findings

Some important observations from the PaySim dataset:

- The dataset contains severe class imbalance.
- Fraudulent transactions in this sample occur in `TRANSFER` and `CASH_OUT` transaction types.
- `TRANSFER` has the highest fraud rate in the dataset.
- `CASH_OUT` has the highest number of fraudulent transactions.
- Fraudulent transactions show different amount and balance patterns compared with legitimate transactions.
- Fraud activity appears in distinct clusters across simulation steps.

These are observations from a synthetic dataset and should not be treated as universal real-world fraud rules.

## 7. Machine Learning Strategy

The planned model development process includes supervised classification, unsupervised anomaly detection, and hybrid risk scoring.

| Experiment | Model | Purpose |
|---|---|---|
| EXP-01 | Logistic Regression | Baseline classification |
| EXP-02 | XGBoost | Main supervised fraud classifier |
| EXP-03 | Isolation Forest | Unsupervised anomaly detection |
| EXP-04 | Tuned XGBoost | Hyperparameter optimization |
| EXP-05 | Hybrid Risk Scoring | Combine supervised and anomaly scores |
| EXP-06 | Hybrid with Threshold Tuning | Optimize fraud detection decisions |

### Evaluation Metrics

Because of severe class imbalance, model evaluation will focus on:

- Precision
- Recall
- F1-score
- Precision-Recall AUC
- ROC-AUC
- Confusion Matrix
- False Positive Rate

The goal is to identify fraudulent transactions while understanding the trade-off between missed fraud cases and incorrectly flagged legitimate transactions.

## 8. Planned System Architecture

The intended system architecture is:

```text
Transaction Data
       |
       v
Data Validation
       |
       v
Behavioral Feature Engineering
       |
       v
Machine Learning Models
       |
       +----------------------+
       |                      |
       v                      v
   XGBoost              Isolation Forest
       |                      |
       +----------+-----------+
                  |
                  v
          Hybrid Risk Scoring
                  |
                  v
          SHAP Explainability
                  |
                  v
             PostgreSQL
                  |
                  v
            FastAPI Backend
                  |
                  v
          Web Monitoring Dashboard
```

Supporting MLOps components will include:

- MLflow for experiment tracking and model management.
- Evidently AI for data and prediction drift monitoring.
- Docker for containerization.
- GitHub Actions for automated testing and CI/CD.
- AWS for cloud infrastructure and deployment.

## 9. Planned Platform Capabilities

The long-term platform is intended to include:

**Transaction Monitoring**
- Single and batch transaction analysis.
- Transaction risk scores.
- Fraud alert generation.
- Transaction history and filtering.

**AI Investigation**
- Model-based fraud probability.
- Anomaly detection results.
- SHAP-based prediction explanations.
- Suspicious transaction indicators.

**Model Monitoring**
- Model performance tracking.
- Data and prediction drift analysis.
- Model version management.
- Retraining workflows with quality gates.

**Web Dashboard**
- Fraud analytics overview.
- Transaction monitoring.
- Fraud investigation interface.
- Model monitoring and performance reports.

These capabilities are planned and are not yet represented as completed application functionality.

## 10. Repository Structure

```text
FinGuard/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   └── exp01_logistic_regression.joblib
│
├── notebooks/
│   ├── 01_data_collection_and_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_preprocessing_and_sql.ipynb
│   └── 04_logistic_regression_baseline.ipynb
│
├── reports/
│   ├── balance_reconciliation.csv
│   ├── data_quality_metrics.csv
│   ├── exp01_validation.csv
│   ├── fraud_distribution_verification.csv
│   ├── sql_quality_checks.csv
│   └── validation_summary.csv
│
├── requirements.txt
├── .gitignore
└── README.md
```

Dataset files and the Python virtual environment are excluded from version control.

## 11. Getting Started

### Prerequisites

- Python 3.12
- PostgreSQL
- Git
- Jupyter Notebook or Visual Studio Code

### Step 1 — Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd FinGuard
```

### Step 2 — Create a Virtual Environment

For Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Step 3 — Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4 — Download the Dataset

Download the PaySim dataset from Kaggle and place the CSV file inside:

```text
data/raw/
```

### Step 5 — Configure PostgreSQL

Create a PostgreSQL database named:

```text
finguard_db
```

Configure database credentials locally using environment variables or a secure password prompt.

Do not commit passwords or database credentials to GitHub.

### Step 6 — Run the Notebooks

Open the `notebooks/` directory in Jupyter Notebook or VS Code and execute the notebooks in numerical order.

## 12. Current Development Status

The project has completed its initial data analysis, behavioral feature engineering, data validation, PostgreSQL integration, and Logistic Regression baseline development.

The next development milestone is implementing XGBoost-based fraud detection and comparing its performance against the Logistic Regression baseline.

Further development will focus on:

- XGBoost model training and optimization.
- Isolation Forest anomaly detection.
- Hybrid fraud risk scoring.
- SHAP explainability.
- MLflow experiment tracking and model registry.
- Data and prediction drift monitoring.
- FastAPI backend development.
- Web dashboard development.
- Docker-based deployment and CI/CD.
- AWS cloud deployment.

## 13. Limitations

- PaySim is a synthetic dataset and may not represent all characteristics of real financial transactions.
- Performance on synthetic data does not guarantee equivalent performance in real-world environments.
- Some balance-related features may contain post-transaction information. Their availability at real-time prediction must be evaluated before production use.
- Historical behavior features depend on simulation steps rather than exact timestamps.
- The platform is intended as a fraud detection and investigation support prototype, not an autonomous transaction-blocking system.

## 14. Author

**Vedika Srivastava**

B.Tech — Computer Science and Engineering

Areas of Interest:
- Machine Learning
- Artificial Intelligence
- AI Engineering
- MLOps

---

**FinGuard AI** is an ongoing project. This repository will be updated as new experiments, models, infrastructure components, and platform capabilities are developed.