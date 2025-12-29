# Spindle Performance Analysis and Production Optimization using Data Science

## 📌 Project Overview
This project focuses on analyzing **spindle monitoring system data** from a textile spinning mill using **Data Science and Machine Learning techniques**.  
The goal is to understand spindle performance, identify production losses, and optimize machine efficiency through data-driven insights.

The dataset contains **large-scale, real industrial data** with multiple operational parameters such as spindle speed, production, stoppages, doffing details, efficiency metrics, and loss indicators.

---

## 🎯 Objectives
- Analyze spindle performance across machines and shifts  
- Identify key factors affecting efficiency and production loss  
- Classify low-efficiency operating conditions  
- Discover hidden performance patterns using clustering  
- Support production optimization and decision-making  

---

## 📊 Dataset Description
The dataset is collected from a **spindle monitoring system** and includes **4,800+ records with 30+ columns**.

**Key features include:**
- Date, Machine Number  
- RPMA, TPIA, HANK  
- Production (KGs)  
- Stop Minutes, Stop Percentage  
- Doffs, Doffing Percentage, Doff Time  
- Utilization (UTL), PEF, AEF  
- Loss-related parameters  

---

## ⚙️ Data Preprocessing
- Handled missing values using **median and mode imputation**  
- Converted date fields and extracted **day, month, year**  
- Performed **feature engineering** (loss ratio, stop impact, doff impact)  
- Applied **standard scaling** to numerical features  
- Ensured clean, model-ready data  

---

## 📈 Exploratory Data Analysis (EDA)
Multiple visualizations were used to understand data behavior:
- Distribution of efficiency  
- Stop percentage vs stop minutes  
- Doff impact on utilization  
- Correlation heatmaps  
- Pair plots for feature relationships  

---

## 🤖 Machine Learning Models

### ✅ Supervised Learning (Classification)
More than one supervised model was implemented:
- **Random Forest Classifier** (with hyperparameter tuning)
- **Gradient Boosting Classifier** (with hyperparameter tuning)

**Target:**  
Classify machines into **Low Efficiency vs Normal Efficiency**

**Evaluation Metrics:**
- Accuracy  
- Confusion Matrix  
- Precision, Recall, F1-score  

---

### ✅ Unsupervised Learning
- **K-Means Clustering** to group spindle performance patterns  
- **PCA (Principal Component Analysis)** for cluster visualization  

This helped identify hidden performance groups among machines.

---

## 🔍 Hyperparameter Tuning
- Used **GridSearchCV** for both supervised models  
- Improved model performance and avoided overfitting  

---

## 📌 Key Results & Insights
- Stop percentage and stop minutes strongly affect efficiency  
- Doffing parameters have a significant impact on production loss  
- Random Forest and Gradient Boosting achieved high classification accuracy  
- Clustering revealed distinct spindle behavior patterns  
- PCA enabled effective visualization of machine performance  

---

## 🛠 Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## 🚀 Conclusion
This project demonstrates how **data science techniques can be effectively applied in the textile industry** to analyze spindle performance, reduce losses, and improve productivity.  
The combination of **supervised and unsupervised learning**, along with advanced preprocessing and tuning, makes this project suitable for **academic submission and real-world industrial applications**.

---

## 📌 Author
**Arun J**  
Data Science Project – Spindle Monitoring System
GITHUB: https://github.com/AntonyArun14/DS_Final_Project
LINKEDIN: https://www.linkedin.com/in/arun-j-370357373/