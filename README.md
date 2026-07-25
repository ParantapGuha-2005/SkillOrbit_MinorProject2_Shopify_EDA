# Shopify E-Commerce Sales: Exploratory Data Analysis & Preprocessing 🛒📊

An end-to-end Exploratory Data Analysis (EDA) and data hygiene pipeline built with Python, analysing 60,000 e-commerce transactions to identify revenue drivers, discounting behaviors, and customer satisfaction trends.

Built as part of the SkillOrbit Machine Learning internship.

**Author:** Parantap Guha

## 📌 Project Overview
This repository contains a structured analytical workflow designed to inspect, clean, and visualise the dataset. The project focuses on data integrity, distribution skewness, and advanced outlier handling (Winsorization) to prepare e-commerce transaction records for business reporting and machine learning modelling.
- Dataset Source: [Shopify Sales Dataset](https://www.kaggle.com/datasets/aliiihussain/shopify-sales-dataset-for-ml-and-eda)
  
## 🗂️ Workflow & Methodology

### 1. Environment Setup & Data Ingestion
* Automated Kaggle API integration (`kaggle.json`) to download and extract dataset archives directly within the environment.
* Import of core data science libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scipy`.

### 2. Structural & Integrity Audit
* Comprehensive audit of dataframe dimensions (**60,000 rows × 17 features**).
* **Data Type Optimisation:** Converted string dates (`order_date`) to standard `datetime64[ns]` format covering transactions from January 2023 to June 2025.
* **Hygiene Verification:** Confirmed **zero missing values** across all columns and **zero duplicate records** or duplicate `order_id` values.

### 3. Outlier Analysis & Statistical Transformation
* **Distribution & Skewness Analysis:** Evaluated numerical features and identified significant right-skewness in `revenue` (1.017) and `profit` (1.017) due to large-basket orders.
* **IQR Outlier Detection:** Applied Interquartile Range (IQR) analysis, detecting ~1,014 high-value outlier transactions (~1.69% of the dataset) in revenue and profit, while confirming zero outliers in bounded metrics (ratings, discounts, shipping).
* **Winsorization (Capping):** Applied 1st and 99th percentile capping to `revenue` and `profit` to reduce statistical skewness (dropping to 0.964) for predictive modeling while preserving original raw values for accurate financial reporting.

### 4. Bivariate & Multivariate Exploration
* Generated a comprehensive **Correlation Heatmap** to map relationships across pricing, discounts, shipping costs, customer ratings, and net profitability.

## 🛠️ Technologies Used
* **Language:** Python 3
* **Data Manipulation & Stats:** Pandas, NumPy, SciPy, Scikit-Learn
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Google Colab

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/ParantapGuha-2005/SkillOrbit_MinorProject2_Shopify_EDA.git](https://github.com/ParantapGuha-2005/SkillOrbit_MinorProject2_Shopify_EDA.git)
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn kaggle
   ```
3. Ensure your Kaggle API key (`kaggle.json`) is placed in the `~/.kaggle/` directory if running the automated download cells, or manually place `shopify_sales_dataset_ml_eda.csv` in the root directory.
4. Launch Jupyter Notebook and open ParantapGuha_MinorProject_1.ipynb:
   ```bash
   jupyter notebook ParantapGuha_MinorProject_2.ipynb
   ```
