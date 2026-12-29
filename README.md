# ds.project
# Heart Disease Prediction Using Machine Learning

## Project Overview

This project focuses on predicting heart disease using Machine Learning techniques. It analyzes patient-related data and uses classification algorithms to predict whether a person has heart disease or not.

The project implements and compares two Machine Learning models: **K-Nearest Neighbors (KNN)** and **Logistic Regression**.

## Project Objectives

- Analyze and understand the heart disease dataset.
- Perform data preprocessing and preparation.
- Split the dataset into training and testing sets.
- Apply feature scaling using StandardScaler.
- Train KNN and Logistic Regression models.
- Evaluate and compare model performance.
- Find the best K value for the KNN model.

## Dataset

The project uses a dataset named `heart.csv`.

The dataset contains patient-related features used to predict heart disease.

The target variable represents two classes:

- `0`: No heart disease.
- `1`: Heart disease.

## Technologies and Libraries

The project was developed using Python and the following libraries:

- **Pandas:** Data loading and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualizations.
- **Scikit-learn:** Machine Learning models and evaluation.

## Project Workflow

### 1. Data Loading and Inspection

- Load the dataset using Pandas.
- Explore the dataset structure.
- Check missing values and duplicate records.

### 2. Data Preprocessing

- Separate features (`X`) and target (`y`).
- Prepare the data for model training.

### 3. Train-Test Split

The dataset is divided into:

- 80% Training Data.
- 20% Testing Data.

### 4. Feature Scaling

StandardScaler is applied to scale the features, which is especially important for the KNN algorithm.

### 5. Model Training

Two classification algorithms are implemented:

**K-Nearest Neighbors (KNN)**

Classifies data based on the nearest data points.

**Logistic Regression**

Uses probabilities to classify observations into one of two classes.

### 6. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 7. Finding the Best K

Different K values from 1 to 20 are tested to identify the value that provides the highest accuracy in the current experiment.

## Results

The project compares KNN and Logistic Regression based on their evaluation metrics.

The results help identify differences in model performance and classification errors.

Actual evaluation results can be added here after running the project.

## Project Structure

```text
Heart-Disease-Prediction/
│
├── heart.csv
├── Heart_Disease_Prediction.ipynb
└── README.md
```

## Team Members

- Wqar Njadat
- Sara Al-Shalabi
- Mohammad Abbasi

## Course Information

- **Course:** Data Science
- **Instructor:** Dr. Yazan Al-Ajlouni
- **University:** Jadara University

## Disclaimer

This project is developed for educational purposes only. It is not intended to replace professional medical advice, diagnosis, or treatment.

## Conclusion

This project demonstrates how Machine Learning techniques can be applied to healthcare-related datasets. By training and comparing KNN and Logistic Regression, we explored the process of data preprocessing, model training, and performance evaluation.
