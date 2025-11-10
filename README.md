## 🎓 Student Performance Prediction using Machine Learning
A Data-Driven Approach to Understanding Factors Affecting Academic Success

## 📌 Project Summary

This project focuses on building a Machine Learning pipeline to analyze and predict students’ academic performance using the Student Performance Dataset (student-mat.csv). The dataset contains demographic, social, and academic attributes of students, enabling us to explore how lifestyle, family background, study habits, and previous grades influence the final exam score (G3).
The goal is to develop a predictive model that can support:

✅ Early student performance warnings
✅ Academic intervention planning
✅ Personalized learning recommendations
This project includes data preprocessing, EDA, feature engineering, modeling, evaluation, and visualization—all implemented in Python.

## 🧠 Introduction

Academic performance prediction has become increasingly important in education systems. Using machine learning, institutions can:
Identify students at risk of low grades
Understand the factors most affecting performance
Optimize academic support programs
Personalize learning strategies
This project solves a supervised machine learning problem where we predict G3 — the final grade of students.

## 📊 Dataset Description
This project uses the Student Alcohol Consumption Dataset (Mathematics Course), sourced from the UCI Machine Learning Repository.

✅ Key Details

Rows: 395 students

Columns: 33 features

Target Variable: G3 (Final grade, range: 0–20)

## ✅ Feature Categories

| Category                | Examples                              |
| ----------------------- | ------------------------------------- |
| **Demographics**        | age, gender, address                  |
| **Family Background**   | famsize, guardian, parents' education |
| **Academic Attributes** | G1, G2, studytime, failures           |
| **Lifestyle Factors**   | freetime, goout, health               |
| **Support Systems**     | schoolsup, famsup, internet           |


## 🔁 Project Workflow
Below is the pipeline used in this project:

                         ┌────────────────────────┐
                         │   Load Dataset (.csv)  │
                         └─────────────┬──────────┘
                                       │
                                       ▼
                         ┌────────────────────────┐
                         │ Exploratory Data Analysis│
                         │ (EDA & Visualization)   │
                         └─────────────┬──────────┘
                                       │
                                       ▼
                        ┌──────────────────────────┐
                        │ Data Preprocessing        │
                        │ - Cleaning                │
                        │ - Label Encoding          │
                        │ - Train-Test Split        │
                        └──────────────┬───────────┘
                                       │
                                       ▼
                  ┌────────────────────────────────────────┐
                  │     Model Building                      │
                  │ - Random Forest Classifier              │
                  │ - XGBoost Classifier                    │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                  ┌────────────────────────────────────────┐
                  │          Model Evaluation               │
                  │ - Accuracy                              │
                  │ - Confusion Matrix                      │
                  │ - Classification Report                 │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                            ✅ Final Results
                            

## 🛠 Technologies Used

| Library                  | Purpose                               |
| ------------------------ | ------------------------------------- |
| **Python 3.x**           | Main programming language             |
| **Pandas / NumPy**       | Data handling & numerical computation |
| **Matplotlib / Seaborn** | Visualizations & EDA                  |
| **Scikit-Learn**         | Preprocessing and ML models           |
| **XGBoost**              | High-performance gradient boosting    |
| **Jupyter Notebook**     | Development environment               |



## 🧹 Data Preprocessing
Steps Performed:

✅ 1. Handling Missing Values
The dataset had no missing values.

✅ 2. Encoding Categorical Variables
Used LabelEncoder for features like:
school, sex, address, famsize, guardian, etc.

✅ 3. Splitting the Data
Used an 80-20 train-test split.

✅ 4. Scaling (if needed)
Tree models do not require feature scaling.

## 🤖 Modeling

✅ Models Trained:

1. Random Forest Classifier
Ensemble-based
Good baseline
Handles non-linear relationships

2. XGBoost Classifier
Advanced boosting algorithm
Fast & highly accurate
Used for final predictions

## ✅ Results

| Model             | Accuracy           | Notes                      |
| ----------------- | ------------------ | -------------------------- |
| **Random Forest** | Good baseline      | Handles many features well |
| **XGBoost**       | Highest accuracy | Best performing model      |


## ✅ Confusion Matrix & Classification Report

Both models were evaluated using:
Precision
Recall
F1-Score
From the results, XGBoost produced the best performance due to strong feature learning capabilities.

## 🌍 Real-World Applications

 1. Early Warning Systems for At-Risk Students
Educational institutions can identify students who may fail or drop out.

 2. Personalized Learning Plans
Counselors can provide targeted support based on predicted weak areas.

 3. Institutional Decision-Making
Helps in improving teaching strategies and optimizing resources.

 4. Adaptive Learning Platforms
Ed-tech platforms can customize learning paths.

 5. Parent-Teacher Insights
Parents can understand progression patterns and work on improvement strategies.

## 🚧 Limitations

❌ Dependency on Data Quality
If attendance or score data is missing/inaccurate, predictions weaken.

❌ Bias in Training Data
If certain groups are underrepresented, the model may behave unfairly.

❌ Hard to Capture Human Behavior
Motivation, mental health, peer group influence, etc., are not captured well.

❌ Dataset Specific
A model trained on one institution may not generalize to another.

## 🚀 Future Enhancements

✅ Add Deep Learning Models
Such as LSTM for sequence-based score prediction.

✅ Deploy as a Web App
Using Flask, FastAPI, or Streamlit.

✅ Integrate Real-Time Dashboards
Allow teachers to monitor live student data.

✅ Use Explainable AI (XAI)
Tools like SHAP to show which factors influence performance most.

✅ Add More Behavioral Data
Mobile usage, sleep patterns, learning habits, etc.

##  🛠 Installation & Setup

✅ 1. Clone Repository

git clone https://github.com/yourusername/student-performance-prediction.git
cd student-performance-prediction

✅ 2. Install Requirements

pip install -r requirements.txt

✅ 3. Run Jupyter Notebook

jupyter notebook

## 📚 References

UCI Machine Learning Repository – Student Performance Dataset

Scikit-learn Documentation

XGBoost Official Documentation

Educational Data Mining (EDM) Research Papers

Kaggle: Student Grade Prediction Datasets

## 🧾 Footer  

**Developed with ❤️**  
👨‍💻 *Team Members:*  
#### **Kshitij Gupta**
- 🎓 B.Tech Computer Science (Data Science & AI)
- 202210101150134  
#### **Harshit Srivastava**
- 🎓 B.Tech Computer Science (Data Science & AI)
- 202210101150132
#### **AloK Kumar Sahal**
- 🎓 B.Tech Computer Science (Data Science & AI)
- 202210101150124
