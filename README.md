# Machine Learning-Based Cancer Risk Assessment and Classification

A machine learning project that predicts a **Low**, **Medium**, or **High** cancer-risk level from demographic, environmental, lifestyle, and symptom-severity inputs. The project includes a Jupyter Notebook for data analysis and model training, plus a Streamlit application for interactive predictions.

> **Important:** This is an academic/demo project built with a public dataset. It is not a medical diagnostic tool and must not be used to make clinical decisions.

## Project Overview

The goal is to explore how patient-related factors in the dataset can be used to classify records into three risk levels. The trained model is connected to a simple web interface so users can enter input values and view a predicted class with its probability breakdown.

## Workflow

1. Load the public **Cancer Patient Data Sets** dataset.
2. Explore the data, target distribution, feature relationships, and data quality.
3. Encode categorical features and scale the input features.
4. Split the data into stratified training and test sets.
5. Apply SMOTE to the training data to address class imbalance.
6. Train and compare Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, and XGBoost models.
7. Tune XGBoost hyperparameters with Optuna, using macro F1 as the optimization metric.
8. Save the trained model and preprocessing objects in a Joblib file.
9. Load the saved model in the Streamlit app to make predictions.

## Tech Stack

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn, XGBoost
- **Class balancing:** imbalanced-learn (SMOTE)
- **Hyperparameter tuning:** Optuna
- **Web application:** Streamlit
- **Model saving/loading:** Joblib

## Repository Structure

```text
machine-learning-based-cancer-risk-assessment-and-classification/
├── cancer_risk_notebook.ipynb   # EDA, preprocessing, model training and evaluation
├── app.py                       # Streamlit prediction interface
├── requirements.txt             # Python dependencies
├── .gitignore                   # Files excluded from Git
└── README.md
```

The notebook creates `cancer_risk_model.joblib` after the training and model-saving cells have run. This generated model file is not included in the repository; create it by running the notebook before starting the app.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/machine-learning-based-cancer-risk-assessment-and-classification.git
cd machine-learning-based-cancer-risk-assessment-and-classification
```

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Train the model

Open `cancer_risk_notebook.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run the cells from top to bottom.

The notebook searches for the dataset in the local project/data folders and attempts to download it using KaggleHub if it is not already available. Internet access is required for the automatic download. If automatic download is unavailable, download the dataset from one of the Kaggle sources referenced in the notebook and place its CSV file in the project folder or `data/` directory.

After the model-saving cell completes, the notebook creates:

```text
cancer_risk_model.joblib
```

Keep this file in the same directory as `app.py`.

### 5. Run the Streamlit application

```bash
streamlit run app.py
```

Streamlit will display a local URL in the terminal. Open that URL in your browser, enter the requested demographic and severity values, and select **Predict risk level**.

## Model Evaluation

The notebook compares multiple classification algorithms and reports:

- Accuracy
- Macro precision
- Macro recall
- Macro F1-score
- Confusion matrix
- Classification report

Macro F1 is used during Optuna tuning so that performance across all three classes is considered.

The notebook discusses perfect scores observed on this public dataset. Such results should be interpreted cautiously: strong class separation and characteristics of this dataset do not establish that the model will generalize to real patient populations. Independent external validation would be required before any real-world use.

## Limitations

- The model is trained on a public dataset and may not represent real-world patient populations.
- The input severity scores are dataset-specific and should not be interpreted as clinically validated measurements.
- Predicted probabilities are model outputs, not confirmed medical probabilities.
- This project is intended for learning and demonstration, not diagnosis, treatment, or clinical decision-making.
