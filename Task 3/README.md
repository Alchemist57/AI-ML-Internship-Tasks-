# Task 3: Heart Disease Prediction

## 📌 Description
A machine learning classification model that predicts whether a person is at risk of heart disease based on medical and lifestyle features.  
The project uses the **Heart Disease UCI dataset** from Kaggle and applies statistical analysis, visualization, and classification modeling.

---

## 🎯 Objective
- Load and preprocess a medical dataset.
- Identify patterns and correlations between health features and heart disease occurrence.
- Train classification models to predict heart disease risk.
- Evaluate performance using accuracy, ROC curve, and confusion matrix.

---

## 📂 Dataset
- **Name:** Heart Disease UCI Dataset
- **Source:** [Kaggle - Heart Disease UCI](https://www.kaggle.com/ronitf/heart-disease-uci)
- **Format:** CSV
- **Features:**
  - age
  - sex
  - cp (chest pain type)
  - trestbps (resting blood pressure)
  - chol (cholesterol)
  - fbs (fasting blood sugar)
  - restecg (resting ECG results)
  - thalach (max heart rate achieved)
  - exang (exercise-induced angina)
  - oldpeak (ST depression)
  - slope, ca, thal
  - target (0 = No disease, 1 = Disease)

---

## ⚙️ Implementation Steps
1. **Data Preprocessing**
   - Checked for missing values and handled accordingly.
   - Encoded categorical variables.
   - Scaled numerical features for uniformity.

2. **Exploratory Data Analysis (EDA)**
   - Histograms for age, cholesterol, and blood pressure distributions.
   - Correlation heatmap to identify relationships.
   - Bar plots for categorical feature impact.

3. **Model Training**
   - Logistic Regression
   - Decision Tree Classifier

4. **Evaluation**
   - Accuracy score
   - Confusion matrix
   - ROC curve and AUC score
   - Feature importance (for Decision Tree)

---

## 🧠 Skills Practiced
- Medical data interpretation
- Binary classification
- Model evaluation with ROC-AUC
- Feature importance analysis

---

## 📊 Example Results
**Logistic Regression**
- Accuracy: 85.6%
- AUC: 0.91

**Decision Tree Classifier**
- Accuracy: 82.3%
- AUC: 0.88

**Key Findings:**
- **Chest pain type**, **max heart rate**, and **ST depression** are strong predictors.
- Logistic Regression slightly outperformed Decision Tree in this dataset.

---

## 📈 Sample Visualization
- ROC curve showing a clear distinction between positive and negative cases.
- Heatmap illustrating strong correlation between certain features and heart disease presence.

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/Alchemist57/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task3_Heart_Disease_Prediction

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
http://localhost:8888/files/Task%203.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296
