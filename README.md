> **Note:** This is the original notebook version. The maintained Streamlit app version lives at [Student-Marks-Prediction-ML-](https://github.com/gauravrvsingh/Student-Marks-Prediction-ML-).

🎓 Student Marks Prediction Using Machine Learning

📌 Project Overview

This project uses Machine Learning regression algorithms to predict students' final mathematics grades based on various student-related attributes. The goal is to explore patterns in student data and evaluate how accurately different ML models can predict final academic performance.

🎯 Objectives

Analyze student academic and personal attributes.

Explore factors associated with students' final grades.

Train multiple Machine Learning regression models.

Compare models using evaluation metrics.

Predict students' final mathematics grades.

📊 Dataset

The project uses the Student Performance Dataset from the UCI Machine Learning Repository.

Dataset: Student Performance

File: student-mat.csv

Target Variable: G3 (Final Grade)

Grade Range: 0–20

The dataset contains student-related attributes such as study time, absences, family background, school information and other factors.

🛠️ Technologies Used

Python

Google Colab

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

🤖 Machine Learning Models

The following regression models are used:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

📈 Evaluation Metrics

The models are evaluated using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

🔍 Project Workflow

Dataset Loading

Data Inspection

Data Preprocessing

Exploratory Data Analysis (EDA)

Feature Selection

Model Training

Model Evaluation

Model Comparison

Grade Prediction

📂 Repository Structure

Student-Marks-Prediction-ML/
│
├── Student_Marks_Prediction.ipynb
├── student-mat.csv
└── README.md

▶️ How to Run the Project

Clone or download this repository.

Open the Jupyter Notebook in Google Colab.

Ensure the dataset student-mat.csv is available.

Run the notebook cells sequentially.

📌 Results

The project compares multiple regression models and identifies the model with the best performance based on the selected evaluation metrics.

Actual evaluation results are available in the notebook after execution.

⚠️ Disclaimer

This project is educational and experimental. Model predictions should not be used as the sole basis for high-stakes decisions regarding students.

👥 Team Project

Developed as part of an academic Machine Learning project.

📚 Dataset Source

UCI Machine Learning Repository — Student Performance Dataset.
