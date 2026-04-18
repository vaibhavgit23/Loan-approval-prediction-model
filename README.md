This project builds a Machine Learning model to predict whether a loan application will be approved or not based on applicant details such as income, credit score, and employment history.

The model is developed using Logistic Regression, a powerful classification algorithm for binary outcomes.
Features

Data preprocessing and cleaning
Feature selection and transformation
Handling imbalanced data using class weights
Model training using Logistic Regression
Performance evaluation using multiple metrics
Visualization of results

Tech Stack:
Python
Pandas
NumPy
scikit-learn
Matplotlib

Dataset
The dataset contains features like:
Income
Credit Score
Loan Amount
Years Employed
Loan Approval Status (Target Variable)

Model Workflow:
Data Collection
Data Cleaning & Preprocessing
Feature Selection
Train-Test Split (80-20)
Model Training (Logistic Regression)
Model Evaluation

Results:
Achieved approximately 88% accuracy on test data
Evaluated using:
Confusion Matrix
Cross-validation
ROC Curve & AUC Score
Demonstrated strong generalization capability

Important Insight:
Initially, the model achieved 100% accuracy, which indicated a potential issue.
Further analysis revealed data leakage through a highly correlated feature.
After removing the leakage:
Model performance became realistic (~88% accuracy)
Improved reliability and trustworthiness of predictions

Visualizations:
Confusion Matrix
ROC Curve (AUC Score)
Train vs Test Accuracy
Feature Importance
