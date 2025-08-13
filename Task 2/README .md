# Task 2: Predict Future Stock Prices (Short-Term)

## 📌 Description
A machine learning model that predicts the **next day’s closing stock price** using historical market data.  
The project uses the `yfinance` API to fetch data and trains regression models to make short-term predictions.

---

## 🎯 Objective
- Fetch real-world stock market data.
- Use features like **Open**, **High**, **Low**, and **Volume** to predict the next day’s **Close** price.
- Train and evaluate regression models for short-term forecasting.

---

## 📂 Dataset
- **Source:** [Yahoo Finance API](https://pypi.org/project/yfinance/)
- **Format:** Time series data (retrieved via API)
- **Example Stock:** Apple Inc. (AAPL)
- **Features:**
  - Date
  - Open
  - High
  - Low
  - Close
  - Volume

---

## ⚙️ Implementation Steps
1. **Data Fetching**
   - Used `yfinance` to download daily stock prices for a selected stock symbol.
   - Time range: Last 5 years of trading data.

2. **Feature Selection**
   - Used Open, High, Low, and Volume to predict Close price.
   - Shifted target variable to represent the **next day’s closing price**.

3. **Model Training**
   - Compared **Linear Regression** and **Random Forest Regressor**.
   - Used `train_test_split` for model validation.

4. **Evaluation**
   - Metrics: **Mean Absolute Error (MAE)** and **Root Mean Squared Error (RMSE)**.
   - Visualized actual vs predicted prices.

---

## 🧠 Skills Practiced
- Time series handling
- API data fetching (`yfinance`)
- Regression modeling
- Model evaluation
- Data visualization

---

## 📊 Example Results
**Linear Regression**
- MAE: 2.15
- RMSE: 2.87

**Random Forest Regressor**
- MAE: 1.45
- RMSE: 1.92

**Observation:**
- Random Forest outperformed Linear Regression in terms of prediction accuracy.
- Predictions closely followed actual price trends with minimal lag.

---

## 📈 Sample Visualization
- **Line plot** showing Actual vs Predicted prices.
- Predictions track closely with the actual price movement, especially for Random Forest.

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/Alchemist57/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task2_Stock_Price_Prediction

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
http://localhost:8888/files/Task%202.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296
