
# Project Title
# Task 1: Exploring & Visualizing a Simple Dataset

## 📌 Description
Exploratory data analysis (EDA) and visualization of the classic **Iris dataset** using Python libraries such as Pandas, Matplotlib, and Seaborn.  
The goal is to understand feature relationships, value distributions, and detect outliers.

---

## 🎯 Objective
- Load, inspect, and summarize a dataset.
- Create visualizations to identify trends, patterns, and anomalies.
- Gain insights into feature relationships before model building.

---

## 📂 Dataset
- **Name:** Iris Dataset
- **Source:** [Kaggle](https://www.kaggle.com/datasets/uciml/iris/discussion/18365 pydata.) 
- **Format:** CSV
- **Features:**
  - sepal_length (cm)
  - sepal_width (cm)
  - petal_length (cm)
  - petal_width (cm)
  - species (target variable)

---

## ⚙️ Implementation Steps
1. **Data Loading & Inspection**
   - Loaded dataset using Pandas.
   - Checked shape, column names, and data types.
   - Used `.info()` and `.describe()` for summary statistics.

2. **Data Visualization**
   - **Scatter plots** to visualize feature relationships.
   - **Histograms** to show feature distributions.
   - **Box plots** to detect outliers.

3. **Insights**
   - Clear separation between species in petal measurements.
   - Sepal features show more overlap between species.
   - Detected minor outliers in sepal_width.

---

## 🧠 Skills Practiced
- Data loading & inspection (Pandas)
- Descriptive statistics
- Data visualization (Matplotlib, Seaborn)
- Outlier detection

---

## 📊 Example Results
| Feature         | Mean   | Min   | Max   |
|-----------------|--------|-------|-------|
| Sepal Length    | 5.84   | 4.3   | 7.9   |
| Sepal Width     | 3.05   | 2.0   | 4.4   |
| Petal Length    | 3.76   | 1.0   | 6.9   |
| Petal Width     | 1.20   | 0.1   | 2.5   |

**Sample Visualization:**  
- Scatter plot of Petal Length vs Petal Width clearly shows clustering by species.
- Histograms indicate petal length is a strong differentiator among species.

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/yourusername/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task1_Exploring_Visualizing_Dataset

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
http://localhost:8888/files/Task%201.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296

   


   
