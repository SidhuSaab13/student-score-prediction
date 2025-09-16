# Student Score Prediction

This project is part of the **Elevvo Machine Learning Internship**.  
The goal is to predict students’ final exam performance (**G3**) using study-related features from the Student Performance dataset (Maths & Portuguese courses).

---

## Project Overview
We explore the relationship between study habits, failures, absences, and prior grades with students’ final exam scores.  
The workflow follows a typical machine learning pipeline:

1. **Data Loading & Cleaning** – handled mis-labeled CSV/Excel files.  
2. **Exploratory Data Analysis (EDA)** – summary statistics, histograms, scatter plots.  
3. **Baseline Model** – Linear Regression (`studytime → G3`).  
4. **Improved Model** – Added `failures` and `absences`.  
5. **Strong Model** – Added prior grades `G1` and `G2` (with note on potential feature leakage).  
6. **Evaluation** – Root Mean Squared Error (RMSE), R² score, parity plots, and residuals distribution.

---

## Results
- **Baseline:** RMSE = 4.44, R² = 0.02  
- **Improved:** RMSE = 4.18, R² = 0.13  
- **Strong:** RMSE = 1.61, R² = 0.87  

Including prior grades gives excellent performance (R² ≈ 0.87).  
⚠️ **Note**: Prior grades may be considered *feature leakage* if grades aren’t available at prediction time, but valid for early-warning forecasting.

---

## Visuals
- Distribution of final grades  
- Studytime vs Final Grade scatter plot  
- Regression line for baseline model  
- Actual vs Predicted parity plot (Model B)  
- Residuals histogram  

---

## Tools & Libraries
- Python 3.9+  
- Pandas  
- Matplotlib  
- Scikit-learn  

---

## Dataset
- Files included: `Maths.csv` and `Portuguese.csv`.  
- Original source: [Kaggle – Student Performance Factors](https://www.kaggle.com/datasets/whenamancodes/student-performance)  
