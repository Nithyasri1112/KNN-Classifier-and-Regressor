# 🤖 K-Nearest Neighbors (KNN) – Classification and Regression

## 📌 Project Overview

This project demonstrates the implementation of the K-Nearest Neighbors (KNN) algorithm for both Classification and Regression tasks using Python and Scikit-learn.

KNN is a supervised Machine Learning algorithm that makes predictions based on the similarity and proximity of data points.

The project includes two implementations:

- **KNN Classifier:** Used to predict categorical outcomes based on the nearest neighboring data points.
- **KNN Regressor:** Used to predict continuous numerical values based on the average values of nearby data points.

## 🎯 Objectives

- Understand the working principle of the K-Nearest Neighbors algorithm.
- Implement KNN for classification and regression.
- Understand the importance of feature scaling.
- Explore the role of K (number of neighbors) in model prediction.
- Evaluate model performance using appropriate metrics.
- Visualize and analyze model predictions.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🤖 Machine Learning Algorithms

### 1. KNN Classifier

KNN Classification is used to predict categorical target values.

The algorithm identifies the K nearest data points and assigns the class based on majority voting among the neighbors.

**Key Concepts:**
- Nearest Neighbor Selection
- Euclidean Distance
- Majority Voting
- Feature Scaling

**Evaluation Metrics:**
- Accuracy Score
- Confusion Matrix
- Classification Report

### 2. KNN Regressor

KNN Regression is used to predict continuous numerical values.

The algorithm identifies the K nearest data points and calculates the average of their target values to generate a prediction.

**Key Concepts:**
- Nearest Neighbor Selection
- Distance Calculation
- Average of Neighbor Values
- Feature Scaling

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the dataset.
3. Understand the dataset using basic exploratory data analysis.
4. Handle missing values if present.
5. Select relevant input features and target variables.
6. Split the dataset into training and testing sets.
7. Apply StandardScaler for feature scaling.
8. Build the KNN Classifier.
9. Predict categorical outcomes.
10. Evaluate classification performance.
11. Build the KNN Regressor.
12. Predict continuous numerical values.
13. Evaluate regression performance.

## 💡 Key Learnings

- Understanding supervised Machine Learning.
- Difference between classification and regression.
- Working principle of K-Nearest Neighbors.
- Importance of K value in prediction.
- Understanding Euclidean distance.
- Feature scaling using StandardScaler.
- Model evaluation using classification and regression metrics.
