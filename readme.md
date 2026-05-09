📈 Stock Price Prediction (Baseline ML Model)
🚀 Overview


This project was developed as part of my internship at Arch Technologies.
The goal was to build a baseline machine learning model for stock price prediction using historical data and time-series feature engineering.

This is an exploratory baseline project, designed to understand how traditional ML models perform on financial time-series data before moving toward more advanced approaches.

🎯 Objective
Understand stock price patterns using historical data
Build a baseline regression model
Apply feature engineering techniques (lag & rolling features)
Evaluate model performance using standard metrics
Visualize predictions vs actual trends

🧰 Tech Stack
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
📊 Workflow
1. Data Preprocessing
Loaded dataset using Pandas
Handled missing values
Performed exploratory data analysis (EDA)

3. Feature Engineering
Created lag features (Lag_1, Lag_2, Lag_3)
Generated rolling mean and rolling standard deviation
Removed NaN values after feature creation

5. Model Building
Split data into training and testing sets
Standardized features using StandardScaler
Trained a Linear Regression model

7. Evaluation
Mean Squared Error (MSE)
Mean Absolute Error (MAE)
R² Score

9. Visualization
Actual vs Predicted plot
Scatter plot (Predicted vs Actual)
Residual distribution
📉 Results

The model achieved low R² score, which is expected for a linear model on highly non-linear stock data.
Error metrics (MSE, MAE) indicated significant deviation between predicted and actual values.

👉 This highlights the limitation of linear models in financial forecasting.

💡 Key Learnings
Stock markets are highly non-linear and volatile
Feature engineering plays a crucial role in performance
Baseline models are essential for benchmarking
Visualization helps in understanding model behavior better than metrics alone
🛠️ Future Improvements

Random Forest & Gradient Boosting models
XGBoost optimization
Time-series cross-validation
LSTM / Deep Learning-based forecasting
Feature expansion (RSI, MACD, returns, volatility indicators)
📌 Status

✔ Baseline Model Completed
🔄 Improvements in progress

🤝 Acknowledgement

This project was completed during my internship at Arch Technologies, which provided the opportunity to work on real-world machine learning problems and strengthen my practical ML skills
