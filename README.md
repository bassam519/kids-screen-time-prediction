# 📱 Screen Time Analysis: Predicting Excessive Screen Usage

## 📌 Overview
This project analyzes **Indian kids' daily screen time habits** and predicts whether a child **exceeds the recommended screen time limit** using **Machine Learning**.  
It includes **Exploratory Data Analysis (EDA)**, **visualizations**, and a **Random Forest Classifier** achieving **97% accuracy**.

---

## 🗂 Dataset Description
The dataset contains demographic, device usage, and behavioral data.

| Feature                          | Description                                 |
|--------------------------------|---------------------------------------------|
| **Age**                       | Age of the child                            |
| **Gender**                    | Male / Female                               |
| **Avg_Daily_Screen_Time_hr**  | Average daily screen time in hours          |
| **Primary_Device**            | The main device used                        |
| **Exceeded_Recommended_Limit**| Target variable: 1 if exceeded, else 0       |
| **Educational_to_Recreational_Ratio** | Ratio of study vs entertainment usage |
| **Health_Impacts**            | Reported negative health effects            |
| **Urban_or_Rural**            | Living area classification                  |

---

## 🎯 Objectives
- Analyze kids' screen usage patterns.
- Visualize key insights using Seaborn & Matplotlib.
- Predict excessive screen time using ML models.
- Evaluate performance using multiple classification metrics.

---

## 🧠 Machine Learning Model
- **Algorithm Used:** `RandomForestClassifier`
- **Why Random Forest?**
  - Handles both numerical and categorical data.
  - Reduces overfitting with ensemble learning.
  - Provides feature importance insights.

---

## 📊 Model Performance

| Metric         | Score (%) |
|---------------|-----------|
| **Accuracy**  | 97.21 |
| **Precision** | 98.00 |
| **Recall**    | 97.00 |
| **F1-Score**  | 97.00 |

> Achieved **97% accuracy** in predicting whether kids exceed the recommended screen time.

---

## 📈 Visualizations
This project includes several visualizations:
- 📊 Distribution of average screen time.
- 📱 Screen time vs. primary device usage.
- ❤️ Health impacts vs. excessive screen usage.
- 🔗 Correlation heatmap for feature analysis.

*(Add screenshots of your plots inside an `/images` folder for better presentation.)*

---

## 🛠 Tech Stack
- **Programming Language:** Python 🐍
- **Libraries & Tools:**
  - `pandas` → Data manipulation
  - `numpy` → Numerical computations
  - `matplotlib` & `seaborn` → Data visualization
  - `scikit-learn` → Machine Learning & evaluation

---

## 🚀 How to Run the Project

### **1. Clone the Repository**
```bash
git clone https://github.com/your-username/screen-time-analysis.git
cd screen-time-analysis
