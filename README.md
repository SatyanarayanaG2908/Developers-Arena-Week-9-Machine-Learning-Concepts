# 🏠 House Price Prediction – Week 9 Machine Learning Project

## 📌 Project Overview
This project implements a **House Price Prediction system** using basic **Machine Learning concepts**.  
It demonstrates the complete ML workflow including data loading, preprocessing, model building, evaluation, visualization, and model improvement using multiple algorithms.

---

## 🎯 Objectives
- Understand core machine learning concepts
- Implement **Linear Regression** for continuous value prediction
- Compare multiple regression models
- Evaluate models using standard metrics
- Visualize predicted vs actual house prices


---

## 📊 Dataset Information
- **Dataset Name:** House Prices Dataset  
- **Rows:** 300+  
- **Columns:** 5+  
- **Target Variable:** `median_house_value`  

### Features Used
- Longitude
- Latitude
- Housing Median Age
- Total Rooms
- Total Bedrooms
- Population
- Households
- Median Income
- Ocean Proximity (categorical)

---

## 🧠 Machine Learning Concepts Covered
- What is Machine Learning
- Supervised Learning
- Linear Regression
- Polynomial Regression
- Decision Tree Regression
- Random Forest Regression
- Train-Test Split
- Model Evaluation

---

## ⚙️ Technologies Used
- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

---

## 🔄 Workflow Steps
1. Load and inspect dataset
2. Handle missing values
3. Encode categorical features
4. Split data into train and test sets
5. Train Linear Regression model
6. Evaluate using MAE, MSE, and R² score
7. Visualize predictions vs actual values
8. Improve model using advanced regressors
9. Compare model performances
10. Save prediction results

---

## 📈 Evaluation Metrics
- **Mean Absolute Error (MAE)**
- **Mean Squared Error (MSE)**
- **R² Score**

---

## 📉 Visualization
- Scatter plot of **Actual vs Predicted Prices**
- Reference line for perfect prediction

---

## 🚀 Models Implemented
| Model | Purpose |
|------|--------|
| Linear Regression | Baseline model |
| Polynomial Regression | Capture non-linearity |
| Decision Tree Regressor | Rule-based prediction |
| Random Forest Regressor | Ensemble learning |

---

## 🏆 Results Summary
- Random Forest achieved the **best R² score**
- Important features identified:
  - Median Income
  - Location (Ocean Proximity)
  - Total Rooms

---

## 🧪 Testing & Validation
- Random state fixed for reproducibility
- Train-test split ratio: 80:20
- Multiple models compared on same test data

---

## Author
**Sri Venkata Satyanarayana Gattu**
