# Diabetes Predictive System

This project is a predictive system that uses **Support Vector Machine (SVM)** to detect whether a person has diabetes or not. The dataset contains around **768 rows** and **9 columns** with various health metrics.

## Dataset

- Features include: Glucose, BMI, Age, Blood Pressure, Insulin, Skin Thickness, Diabetes Pedigree Function, etc.
- Target: Outcome (0 = Not Diabetic, 1 = Diabetic)

## Approach

1. Load the dataset into a pandas DataFrame.
2. Analyze and explore the dataset (`.head()`, `.describe()`, value counts).
3. Standardize the features using `StandardScaler`.
4. Split the dataset into training and testing sets (80% train, 20% test) with stratification.
5. Train a **Support Vector Classifier** (SVM) with a linear kernel.
6. Evaluate the model using accuracy score on both training and testing data.
7. Create a predictive system to classify new inputs.

## How to Run

1. Make sure Python and required libraries (`numpy`, `pandas`, `scikit-learn`) are installed.
2. Run the script `diabetes_svm.py` or the Jupyter notebook.
3. Input new data to test the predictive system.

## Results

- Training Accuracy: ~79%  
- Testing Accuracy: ~77%  

## How to Run
1. Open the notebook in **Google Colab**
2. Run all cells to reproduce results

[![View Notebook](https://img.shields.io/badge/Open%20in%20GitHub-181717?logo=github)](https://github.com/Javeriafazal/diabetes-predictive-system/blob/main/Project_2_Diabetes_Prediction.ipynb)

