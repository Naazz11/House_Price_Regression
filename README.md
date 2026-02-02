**🏠 House Price Prediction — Machine Learning Project
📌 Project Overview**

This project focuses on predicting California housing prices using Machine Learning regression models. The goal is to understand model behavior, compare algorithms, and evaluate performance using proper metrics.

Two main models were implemented:
Linear Regression
Random Forest Regressor

The project demonstrates a complete ML workflow including preprocessing, feature engineering, model training, evaluation, and comparison.

**📂 Dataset**
Dataset: California Housing Prices

**Source: Kaggle**
Target Variable: median_house_value
The dataset contains information such as:
Location (latitude, longitude)
Median income
Number of rooms, bedrooms
Population, households
Ocean proximity (categorical feature)

**⚙️ Data Preprocessing**
The following preprocessing steps were applied:
Handling missing values
Encoding categorical feature (ocean_proximity) using One-Hot Encoding
Log transformation of skewed features:
total_rooms
total_bedrooms
population
households

**Feature engineering:**
household_rooms = total_rooms / households
Train-test split (80% training, 20% testing)
Feature scaling using StandardScaler (for Linear Regression)

**🤖 Models Used
1️⃣ Linear Regression**
Baseline regression model
Assumes linear relationship between features and target

**2️⃣ Random Forest Regressor**
Ensemble learning method
Handles non-linear relationships
Reduces overfitting using multiple decision trees

**📊 Evaluation Metrics**
Models were evaluated using:
MAE (Mean Absolute Error)
RMSE (Root Mean Squared Error)
R² Score

**📈 Results**
Model             	R² Score	        Interpretation
Linear Regression  	0.66	             Moderate performance; struggles with non-linearity
Random Forest     	0.80	                 Strong performance; captures complex patterns
**🔍 Key Insight**
Random Forest significantly outperformed Linear Regression because housing prices depend on non-linear feature interactions, which tree-based ensemble methods handle effectively.

**🧠 Learning Outcomes**
This project demonstrates:
End-to-end ML workflow
Importance of preprocessing before train-test split
Effect of scaling on linear models
Comparison of linear vs ensemble methods
Understanding bias vs variance in models
**🛠️ Technologies Used**
Python
Pandas
NumPy
Scikit-Learn
Matplotlib / Seaborn

**🚀 How to Run**
pip install pandas numpy scikit-learn matplotlib seaborn

**👩‍💻 Author**
Faryal Naz
Computer Science Graduate | Data Science Enthusiast
