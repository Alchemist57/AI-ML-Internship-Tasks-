# Task 6: House Price Prediction

## 📌 Description
A machine learning regression model that predicts **house prices** based on property features such as size, number of bedrooms, and location.  
The project uses the **House Price Prediction dataset** from Kaggle and applies preprocessing, regression modeling, and performance evaluation.

---

## 🎯 Objective
- Load and preprocess a real estate dataset.
- Train a regression model to predict house prices.
- Compare model performance using error metrics.
- Visualize predicted vs actual prices.

---

## 📂 Dataset
- **Name:** House Price Prediction Dataset
- **Source:** [Kaggle](https://www.kaggle.com/)
- **Format:** CSV
- **Example Features:**
  - Square footage
  - Number of bedrooms
  - Number of bathrooms
  - Location
  - Year built
  - Price (target variable)

---

## ⚙️ Implementation Steps
1. **Data Preprocessing**
   - Handled missing values.
   - Encoded categorical variables (e.g., location).
   - Scaled numerical features for better model performance.

2. **Exploratory Data Analysis (EDA)**
   - Histograms for price distribution.
   - Correlation heatmap between features and price.
   - Scatter plots to observe trends.

3. **Model Training**
   - Linear Regression
   - Gradient Boosting Regressor

4. **Evaluation**
   - Metrics: **Mean Absolute Error (MAE)** and **Root Mean Squared Error (RMSE)**.
   - Visualized predicted vs actual prices.

---

## 🧠 Skills Practiced
- Regression modeling
- Feature engineering
- Data visualization
- Model evaluation

---

## 📊 Example Results
**Linear Regression**
- MAE: \$43,500
- RMSE: \$59,200

**Key Findings:**
- Gradient Boosting significantly outperformed Linear Regression.
- Location and house size were the most influential features.

---

## 📈 Sample Visualization
- Scatter plot showing actual vs predicted prices.
- Gradient Boosting predictions clustered closer to the diagonal (perfect prediction) line.

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/Alchemist57/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task6_House_Price_Prediction

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
http://localhost:8888/files/Task%206.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296
