# DATA-CLEANING
# 🏙️ Airbnb NYC 2019 — Data Cleaning & Imputation

This project focuses on **data preprocessing and missing value imputation** for the **Airbnb NYC 2019 dataset**.  
The dataset contains listings information for Airbnb properties across New York City, including neighborhood, price, availability, and reviews.

---

## 📊 Dataset Information

**Source:** [Airbnb NYC 2019 Dataset (Kaggle)](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)

**File used:** `AB_NYC_2019.csv`

**Key columns include:**
- `name` — Listing name  
- `host_id` — Unique ID of the host  
- `neighbourhood_group` — Location category (Manhattan, Brooklyn, etc.)  
- `price` — Price per night  
- `reviews_per_month` — Average number of reviews per month  
- `availability_365` — Days available per year  

---

## ⚙️ Steps Performed

### 1. Importing Libraries
```python
import pandas as pd
import numpy as np
df = pd.read_csv("/content/AB_NYC_2019.csv")
df.head()
df.isna().sum()
. Imputing Missing Values — Numerical Columns

Missing values in the reviews_per_month column were filled with the mean value of the column.

mean_value = df["reviews_per_month"].mean()
df["reviews_per_month"].fillna(mean_value, inplace=True)

5. Imputing Missing Values — Categorical Columns

The next step (in progress) involves imputing missing categorical data using the mode or most frequent value.

🧹 Data Cleaning Objectives

Handle missing numerical and categorical data

Prepare the dataset for further exploratory data analysis (EDA) or machine learning

Ensure data consistency and completeness

📁 Folder Structure
├── AB_NYC_2019.csv
├── data_cleaning.ipynb
├── README.md

💡 Future Work

Perform EDA and visualize trends

Feature engineering for model training

Build predictive models (e.g., price prediction)

✨ Author

Sarthak Gupta
📧 [Your Email or LinkedIn]
🧠 Aspiring Data Scientist | ML Enthusiast
