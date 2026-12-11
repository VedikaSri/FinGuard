# FinGuard
### Intelligent Fraud Detection and Transaction Risk Analytics Platform

FinGuard is an end-to-end machine learning project designed to detect potentially fraudulent financial transactions through behavioral feature engineering, supervised learning, anomaly detection, and transaction risk analysis.

The project combines machine learning, data engineering, database integration, model explainability, and MLOps practices to build a fraud analytics platform that can identify suspicious transaction patterns and support fraud investigation.

Built using the PaySim synthetic financial transaction dataset, FinGuard aims to explore how machine learning systems can handle highly imbalanced financial data and evolve into a deployable transaction risk analytics platform.

---

## 1. Problem Statement

Financial fraud detection is a challenging classification problem because fraudulent transactions represent only a very small proportion of total financial activity.

Traditional accuracy-based evaluation can be misleading in highly imbalanced datasets. A model may achieve high accuracy while failing to identify fraudulent transactions.

FinGuard explores machine learning approaches that identify suspicious transaction patterns while balancing fraud detection performance, missed fraud cases, and false-positive rates.

## 2. Project Objectives

- Analyze financial transaction patterns and identify potential indicators of fraud.
- Perform data validation and data quality checks.
- Develop behavioral features using transaction and account history.
- Build supervised machine learning models for fraud classification.
- Explore unsupervised anomaly detection techniques.
- Combine model outputs to generate transaction risk scores.
- Implement explainability to understand model predictions.
- Integrate transaction data and prediction results with PostgreSQL.
- Develop an API-based backend and interactive monitoring dashboard.
- Establish an MLOps workflow for experiment tracking, evaluation, and monitoring.
- Explore cloud deployment using AWS.

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Database | PostgreSQL, SQL |
| Database Integration | SQLAlchemy, Psycopg |
| Model Persistence | Joblib |
| Experiment Tracking | MLflow |
| Explainable AI | SHAP |
| Model Monitoring | Evidently AI |
| Backend | FastAPI, Pydantic |
| Testing | Pytest |
| Frontend | React / Next.js, Tailwind CSS |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Cloud | AWS |

*Technologies will be integrated progressively as development advances.*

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

Fraudulent transactions represent approximately 0.129% of all records, making this a highly imbalanced classification problem.

This makes precision, recall, F1-score, and Precision-Recall AUC particularly important evaluation metrics.

The original dataset is not included in this repository. It can be downloaded from Kaggle and placed inside `data/raw/`.

## 5. Data Engineering and Feature Engineering

The project uses Python, Pandas, NumPy, SQL, and PostgreSQL to prepare and manage transaction data.

Feature engineering focuses on capturing behavioral patterns across different dimensions.

### Transaction Context
- Transaction type and destination characteristics.
- Transaction amount relative to sender balance.
- Zero sender balance indicator.

### Balance Behavior
- Sender and receiver balance changes.
- Direction-aware balance reconciliation.
- Absolute balance reconciliation errors.

### Historical Transaction Behavior
- Previous transaction count.
- Previous transaction amount total.
- Previous average transaction amount.
- Previous unique recipients.
- Time since the sender's previous active simulation step.

### Spending Deviation
- Current transaction amount compared with historical average.
- Current transaction amount relative to historical average.

Historical features are designed to use prior simulation steps rather than future transaction activity.

**Data availability consideration:** Some balance-related features depend on post-transaction information. Their suitability for real-time prediction is evaluated separately from features available before transaction processing.

## 6. Machine Learning Approach

FinGuard explores a combination of supervised classification and unsupervised anomaly detection.

### Supervised Learning

**Logistic Regression**
- Establishes a baseline classification model.
- Provides a reference for comparing more advanced algorithms.
- Uses class weighting and validation-based threshold selection.

**XGBoost**
- Serves as the main supervised fraud classification approach.
- Supports experiments with different feature configurations.
- Evaluates class imbalance handling and validation-based threshold selection.

### Unsupervised Learning

**Isolation Forest**
- Identifies unusual transaction patterns.
- Explores anomaly detection without relying entirely on fraud labels.
- Provides an additional signal for transaction risk analysis.

### Hybrid Risk Scoring

The planned hybrid approach combines supervised fraud probabilities and anomaly detection scores to generate a transaction risk score.

### Model Explainability

SHAP will be used to investigate feature contributions and understand why a model identifies a transaction as suspicious.

### Evaluation Metrics

Model performance is evaluated using:

- Precision
- Recall
- F1-score
- Precision-Recall AUC
- ROC-AUC
- Confusion Matrix
- False Positive Rate

The objective is not simply to maximize accuracy, but to understand the trade-off between detecting fraud and incorrectly flagging legitimate transactions.

## 7. Database and MLOps Architecture

### PostgreSQL

PostgreSQL serves as the relational database layer for managing transaction data, engineered features, predictions, and monitoring information.

### MLflow

MLflow is planned for:
- Experiment tracking.
- Parameter and metric logging.
- Model artifact management.
- Model versioning and registry.
- Model comparison and promotion.

### Model Monitoring

Evidently AI will support:
- Data drift analysis.
- Prediction drift monitoring.
- Model performance monitoring.
- Retraining decisions based on monitoring results.

Retraining workflows will include model evaluation and quality gates rather than automatically promoting every newly trained model.

## 8. Planned System Architecture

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
             Machine Learning
                     |
             +-------+-------+
             |               |
             v               v
          XGBoost       Isolation Forest
             |               |
             +-------+-------+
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

Supporting infrastructure will include MLflow, Evidently AI, Docker, GitHub Actions, and AWS.

## 9. Planned Platform Capabilities

### Transaction Monitoring
- Single and batch transaction analysis.
- Transaction risk scores.
- Fraud alert generation.
- Transaction history and filtering.

### AI-Assisted Investigation
- Model-based fraud probability.
- Anomaly detection results.
- SHAP-based prediction explanations.
- Suspicious transaction indicators.

### Model Monitoring
- Model performance tracking.
- Data and prediction drift analysis.
- Model version management.
- Retraining workflows with quality gates.

### Web Dashboard
- Fraud analytics overview.
- Transaction monitoring.
- Fraud investigation interface.
- Model monitoring and performance reports.

These are intended platform capabilities and will be implemented progressively.

## 10. Repository Structure

```text
FinGuard/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_collection_and_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_preprocessing_and_sql.ipynb
│   ├── 04_logistic_regression_baseline.ipynb
│   └── 05_xgboost_fraud_detection.ipynb
│
├── models/
├── reports/
├── src/
├── tests/
│
├── requirements.txt
├── .gitignore
└── README.md
```

The repository structure will expand as additional application and MLOps components are developed. Dataset files, local database files, credentials, and virtual environments are excluded from version control.

## 11. Getting Started

### Prerequisites
- Python 3.12
- PostgreSQL
- Git
- Jupyter Notebook or Visual Studio Code

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd FinGuard
```

### Create a Virtual Environment

For Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Download the Dataset

Download the PaySim dataset from Kaggle and place the CSV file inside:

```text
data/raw/
```

### Configure PostgreSQL

Create a PostgreSQL database named:

```text
finguard_db
```

Configure database credentials locally using environment variables or a secure password prompt. Never commit credentials to GitHub.

### Run the Notebooks

Open the `notebooks/` directory in Jupyter Notebook or VS Code and execute the notebooks in numerical order.

## 12. Limitations

- PaySim is a synthetic dataset and may not represent all characteristics of real financial transactions.
- Performance on synthetic data does not guarantee equivalent performance in real-world environments.
- Some balance-related features use post-transaction information and require separate evaluation before real-time prediction.
- Historical behavior features depend on simulation steps rather than exact timestamps.
- The platform is intended as a fraud detection and investigation support prototype, not an autonomous transaction-blocking system.

## 13. Author

**Vedika Srivastava**

B.Tech — Computer Science and Engineering

Areas of Interest:
- Machine Learning
- Artificial Intelligence
- AI Engineering
- MLOps

---

## 14. Development Progress

**Current Milestone:** Initial machine learning pipeline development.

### Completed
- [x] Data Collection and Exploratory Data Analysis
- [x] Behavioral Feature Engineering
- [x] Data Validation and PostgreSQL Integration
- [x] Logistic Regression Baseline

### In Progress
- [ ] XGBoost Fraud Detection
- [ ] Feature Set Comparison

### Upcoming
- [ ] Isolation Forest Anomaly Detection
- [ ] Hybrid Risk Scoring
- [ ] SHAP Explainability
- [ ] MLflow Experiment Tracking
- [ ] Model Monitoring and Retraining
- [ ] FastAPI Backend
- [ ] Web Dashboard
- [ ] Docker and CI/CD
- [ ] AWS Deployment

---

*FinGuard is an ongoing machine learning and MLOps project. Development progress and new implementation milestones will be updated regularly.*
