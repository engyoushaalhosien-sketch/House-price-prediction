# House-price-prediction
📊 Housing Price Prediction باستخدام Linear Regression (Python & R)
📌 Overview

This project focuses on building a robust and interpretable housing price prediction model using Linear Regression. It combines both Python for data preprocessing and exploratory data analysis (EDA), and R for statistical modeling and rigorous evaluation.

The project follows an end-to-end data science workflow, including data exploration, feature engineering, model building, and statistical validation of model assumptions.

🎯 Objectives
Analyze housing data to identify key price drivers
Build a predictive model using Linear Regression
Evaluate model performance using statistical methods in R
Validate core regression assumptions to ensure model reliability
🛠️ Technologies Used
Python (EDA & Data Preprocessing)
R (Statistical Modeling & Evaluation)
Pandas, NumPy
Matplotlib, Seaborn
R stats package
R MASS package (Stepwise Selection)
🔍 Methodology
1. Exploratory Data Analysis (EDA)
Data inspection and summary statistics
Missing value analysis
Feature relationship exploration
2. Data Preprocessing
Encoding categorical variables
Feature transformation
Log transformation of key variables:
log_price
log_area
📈 Model Development (R)
🔹 Model 1: Linear Regression
model = lm(price ~ . , data = df)
summary(model)

Results:

Residual Standard Error: 1,070,000
Multiple R-squared: 0.6801
Adjusted R-squared: 0.6729
F-statistic: 94.24
p-value: < 2.2e-16

✅ Conclusion:
The model is statistically significant and explains a substantial portion of the variance in housing prices.

🔹 Model 2: Log-Transformed Model
model_log = lm(log_price ~ . , data = df)
summary(model_log)

Results:

Residual Standard Error: 0.2059
Multiple R-squared: 0.7005
Adjusted R-squared: 0.6938
F-statistic: 103.7
p-value: < 2.2e-16

✅ Conclusion:
The log-transformed model shows improved performance and better explanatory power, making it more reliable.

📊 Model Diagnostics
🔹 Multicollinearity

No evidence of multicollinearity was detected among the independent variables.

🔹 Feature Selection (Stepwise AIC)
library(MASS)
step = stepAIC(model_log, direction = "both")

Selected Features:

bedrooms
bathrooms
stories
mainroad
guestroom
basement
hotwaterheating
airconditioning
parking
prefarea
furnishingstatus
log_area

✅ Conclusion:
All selected features are statistically significant and contribute meaningfully to the model.

🧪 Statistical Assumption Testing
🔹 Normality Test (Shapiro-Wilk)
W = 0.99346
p-value = 0.01827

📌 Indicates slight deviation from normality, which is acceptable given the sample size.

🔹 Homoscedasticity Test (Goldfeld-Quandt)
GQ = 1.0708
p-value = 0.291

✅ No evidence of heteroscedasticity (constant variance assumption holds).

📌 Key Insights
The model is highly statistically significant
Log transformation improves model performance
All selected features are important predictors
Model assumptions are largely satisfied
🚀 How to Run
Run the Python notebook for EDA and preprocessing
Execute the R code for model training and evaluation
Review outputs and statistical diagnostics
🔮 Future Improvements
Apply advanced models (Random Forest, XGBoost)
Improve feature engineering
Deploy the model as an API or web application
Perform cross-validation for better generalization
👨‍💻 Author Notes

This project demonstrates the integration of:

Machine Learning
Statistical Modeling
Data-driven decision making
💡 Disclaimer

This project is developed for educational and analytical purposes as part of a data science learning journey.
Author : Yusha Alhussein
