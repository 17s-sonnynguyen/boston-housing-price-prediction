# 🏠 Boston Housing Price Prediction

## 📌 Overview
This project aims to build a machine learning model to predict **housing prices in Boston** using various socioeconomic, environmental, and structural features.

The dataset used is the classic **Boston Housing dataset**, which contains information such as crime rate, number of rooms, pollution levels, and income distribution.

---

## 🎯 Objective
The main goal of this project is to:

- Predict housing prices (`MEDV`)
- Identify the key factors that influence house prices
- Compare different machine learning models to find the best performer

---

## ❓ Problem Statement
> Which factors most strongly influence housing prices in Boston, and how accurately can we predict these prices using the available data?

---

## 📊 Dataset Description
The dataset includes multiple features related to housing and neighborhood conditions.

### 🔑 Target Variable
- **MEDV**: Median value of owner-occupied homes (in $1000s)

### 📈 Example Features
- `RM` – Average number of rooms per dwelling  
- `LSTAT` – Percentage of lower status population  
- `CRIM` – Crime rate per capita  
- `NOX` – Nitric oxide concentration (pollution)  
- `DIS` – Distance to employment centers  

---

## 🔍 Project Workflow

### 1. Data Understanding (EDA)
- Explored data structure and distributions  
- Analyzed correlations between features and housing prices  
- Identified key variables influencing price  

### 2. Data Preprocessing
- Checked for missing values (none found)  
- Split dataset into training and testing sets  
- Applied feature scaling for Linear Regression  

### 3. Modeling
- **Linear Regression** (baseline model)  
- **Random Forest Regressor** (advanced model)  

### 4. Evaluation
Models were evaluated using:
- **RMSE (Root Mean Squared Error)**
- **R² Score**

---

## 🤖 Models Used

| Model               | Description                              |
|--------------------|------------------------------------------|
| Linear Regression  | Simple and interpretable baseline model  |
| Random Forest      | Handles non-linear relationships better  |

---

## 📊 Results
- Random Forest achieved **better performance** than Linear Regression  
- Lower RMSE and higher R² indicate improved predictive accuracy  

---

## 🔍 Key Insights
- **Number of rooms (`RM`)** positively impacts house prices  
- **Lower status population (`LSTAT`)** negatively impacts prices  
- Environmental and socioeconomic factors play a significant role  

---

## 🚀 Future Improvements
- Hyperparameter tuning for better performance  
- Try advanced models (e.g., XGBoost, Gradient Boosting)  
- Feature engineering for improved predictions  

---

## 💡 Real-World Impact
This project demonstrates how machine learning can be used to:
- Estimate property values  
- Support real estate decision-making  
- Analyze factors affecting housing markets  

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## ✅ Conclusion
This project successfully builds a predictive model for Boston housing prices and highlights the most important factors influencing property value. The Random Forest model proved to be the most effective for this task.