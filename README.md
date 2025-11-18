
---
# 📊 Consumer Behavior Analysis in Australia — Hacktiv8 Milestone 2

This project presents an end-to-end **consumer behavior and retail sales analysis** using **Python, SQL, and Tableau**. The goal is to explore retail sales trends in Australia from **2013–2017**, uncover behavioral patterns across regions, product categories, and customer segments, and communicate insights using an **interactive Tableau dashboard**.

This project was completed as part of **Hacktiv8 CODA – Milestone 2**.

---

## 📌 Project Summary

In this project, I:

### **🧹 Data Preparation**

* Performed extensive cleaning using **Pandas**, including:

  * Handling missing values
  * Removing inconsistent or invalid entries
  * Standardizing categorical and numeric fields
  * Ensuring time-series fields follow valid date formats

* Conducted feature engineering:

  * Extracted year, month, and quarter from transaction dates
  * Created aggregated metrics (e.g., average order value, quantity per purchase)

---

### **📊 Exploratory Data Analysis (EDA)**

* Analyzed consumer behavior across:

  * States and regions
  * Customer types
  * Product categories
  * Multi-year trends (2013–2017)

* Used:

  * **Matplotlib & Seaborn** for static visualizations
  * **NumPy & SciPy** for descriptive and inferential statistics
  * **Correlation analysis** to find relationships among variables
  * **Hypothesis testing (t-test, ANOVA)** where relevant

---

### **📈 Dashboard Visualization**

* Built an interactive dashboard on **Tableau Public**, featuring:

  * Sales trends over time
  * State-level comparisons
  * Top-performing product categories
  * Consumer segment breakdowns
  * Dynamic filters for exploratory insights

* Designed the dashboard to be:

  * Insightful
  * User-friendly
  * Accessible to both technical and non-technical audiences

---

## 📁 Project Structure

```
├── P1M2_Aniszou.ipynb           # Data cleaning, EDA, statistical analysis
└── README.md                   # Project documentation
```

---

## 📊 Visual Dashboard (Tableau)
Tableau URL:

```
https://public.tableau.com/app/profile/anis.zou1289/viz/P1M2_Aniszou/Dashboard
```

---

## 📄 Dataset Overview

The dataset contains retail transactions across Australia (2013–2017) with features such as:

| Field            | Description                    |
| ---------------- | ------------------------------ |
| Order Date       | Transaction timestamp          |
| State            | Region where purchase occurred |
| Product Category | Category of purchased item     |
| Customer Type    | New vs Returning customer      |
| Price            | Unit price                     |
| Quantity         | Units purchased                |
| Total Sales      | Price × Quantity               |

---

## 🛠 Technologies Used

### **Languages**

* Python
* SQL

### **Python Libraries**

* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook

### **Visualization**

* Tableau Public

---

## 🎯 Key Learning Outcomes

Through this project, I learned to:

* Perform **end-to-end retail analytics**, from raw data → insights → dashboard
* Apply **exploratory, descriptive, and inferential** statistical analysis
* Clean and transform real-world time-series data using **Pandas**
* Visualize trends and distributions using **Matplotlib** and **Seaborn**
* Use **SciPy** for hypothesis testing and deeper analytical validation
* Build interactive dashboards in **Tableau Public**
* Translate complex datasets into clear, actionable business insights
* Communicate findings through structured storytelling and visual analytics

---
