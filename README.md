# Telco Customer Churn Classification Project

This project demonstrates a complete machine learning workflow for predicting customer churn using the Telco Customer Churn dataset. It covers data preprocessing, model training with various classifiers, evaluation metrics, and handling imbalanced data through different sampling techniques.

## Dataset

The dataset used is `WA_Fn-UseC_-Telco-Customer-Churn.csv`, which contains customer information and churn status for a telecommunications company.

## Project Structure

- `classification.ipynb`: Jupyter notebook containing the complete analysis
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: Dataset file
- `README.md`: This file

## Key Steps

1. **Data Loading and Preprocessing**
   - Load the dataset
   - Handle missing values and data types
   - Encode categorical variables using one-hot encoding
   - Split data into training and testing sets
   - Standardize features

2. **Model Training**
   - KNN Classifier
   - Decision Tree Classifier
   - Random Forest Classifier
   - Naive Bayes (Gaussian and Bernoulli)
   - SVM Classifier
   - Logistic Regression

3. **Model Evaluation**
   - Classification reports
   - Confusion matrices
   - ROC AUC scores
   - Comparison table of all models

4. **Handling Imbalanced Data**
   - Oversampling techniques: Random Oversampling, SMOTE, ADASYN, SVMSMOTE
   - Undersampling techniques: Random Undersampling, ALLKNN, Tomek Links
   - Combined techniques: SMOTEENN
   - Evaluation of sampling impact on Decision Tree classifier

## Results

### Best Overall Model (Before Sampling)
- **Random Forest** performs best across most metrics.

### Best Sampling Technique for Decision Tree
- **SMOTEENN** (combination of SMOTE and Edited Nearest Neighbors) achieves the highest scores:
  - F1-Score: 0.8058
  - Recall: 0.8068
  - ROC AUC: 0.8058

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- imbalanced-learn
- matplotlib
- seaborn

## Installation

1. Clone or download the project
2. Install required packages:
   ```bash
   pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn
   ```
3. Run the Jupyter notebook `classification.ipynb`

## Usage

Open `classification.ipynb` in Jupyter Notebook or JupyterLab and run the cells sequentially to reproduce the analysis.

## License

This project is for educational purposes. The dataset is publicly available for research use.# Complete_Classification
