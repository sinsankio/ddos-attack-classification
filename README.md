# DDOS Attack Classification: Data Preprocessing & Unsupervised ML

## Overview
This project focuses on the classification of Distributed Denial of Service (DDOS) attacks using unsupervised machine learning techniques. The workflow is divided into two main stages:
- **Data Preprocessing & Exploratory Data Analysis (EDA)**
- **Unsupervised ML Model Training & Evaluation**

All major implementations are documented in the `notebooks` directory:
- `eda_data_preprocessing.ipynb`
- `unsupervised_ml_model.ipynb`

---

## 1. Data Preprocessing & EDA
Implemented in `notebooks/eda_data_preprocessing.ipynb`.

### Key Steps:
- **Loading Data:**
  - Loads raw data from ARFF files (`data/final-dataset.arff`).
  - Converts to pandas DataFrame and decodes byte strings.
- **Data Cleaning:**
  - Fixes parsing issues and ensures correct data types for all columns.
  - Handles missing values and removes duplicates.
- **Feature Engineering:**
  - Splits features and target labels.
  - Applies transformations to categorical and numerical columns.
- **Exploratory Analysis:**
  - Descriptive statistics and data visualization using matplotlib and seaborn.

---

## 2. Unsupervised ML Model Training
Implemented in `notebooks/unsupervised_ml_model.ipynb`.

### Key Steps:
- **Data Preparation:**
  - Loads preprocessed data (`data/preprocessed/data_cleaned_reduced.csv`).
  - Normalizes numerical features using MinMaxScaler (range: -1 to 1).
- **Model Training:**
  - **K-Means Clustering:**
    - Trains a KMeans model to separate normal and attack traffic.
    - Visualizes clusters and centroids using PCA.
    - Evaluates clustering accuracy and generates confusion matrix.
  - **Hierarchical Clustering:**
    - Performs hierarchical clustering and visualizes dendrograms.
    - Assigns cluster labels and evaluates using confusion matrix and classification report.
  - **t-SNE + KMeans:**
    - Applies t-SNE for dimensionality reduction, followed by KMeans clustering.
    - Visualizes clusters and evaluates performance.
- **Model Exporting:**
  - Saves trained models and scalers in the `models/` directory with accuracy in filenames.
- **Model Inferencing:**
  - Provides an interactive function for DDoS attack prediction using saved models.
  - Accepts user input for features, applies scaling, and predicts cluster/classification.

---

## Installation & Environment Setup

To run the notebooks and scripts, set up a Python virtual environment and install dependencies:

```powershell
# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

# Install required packages
pip install -r requirements.txt
```

**Required packages:**
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- scipy
- imbalanced-learn
- lime
- shap
- Jinja2

---

## Directory Structure
```
├── data/
│   ├── final-dataset-short.arff
│   ├── final-dataset.arff
│   └── preprocessed/
│       └── data_cleaned_reduced.csv
├── models/
│   ├── scalers/
│   │   └── minmax_scaler.joblib
│   └── unsupervised/
│       ├── hierarchical_*.joblib
│       ├── kmeans_*.joblib
│       └── tsne_kmeans_*.joblib
├── notebooks/
│   ├── eda_data_preprocessing.ipynb
│   └── unsupervised_ml_model.ipynb
├── requirements.txt
```

---

## Further Improvements
- **Feature Selection:**
  - Apply advanced feature selection techniques to improve clustering performance.
- **Model Tuning:**
  - Experiment with different clustering algorithms and hyperparameters.
  - Use silhouette scores or other metrics for optimal cluster selection.
- **Dimensionality Reduction:**
  - Explore other dimensionality reduction methods (e.g., UMAP, ICA).
- **Automated Pipeline:**
  - Build an automated pipeline for data preprocessing, model training, and evaluation.
- **Deployment:**
  - Develop a REST API or web interface for real-time DDoS attack prediction.
- **Explainability:**
  - Integrate explainable AI tools (e.g., LIME, SHAP) for model interpretation.
- **Robust Validation:**
  - Use cross-validation and larger validation sets for more reliable evaluation.

---

## References
- See `notebooks/eda_data_preprocessing.ipynb` and `notebooks/unsupervised_ml_model.ipynb` for full implementation details and code walkthroughs.
