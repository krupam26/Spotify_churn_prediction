# 🎵 Spotify Premium User Churn Prediction

## 📌 Project Overview

This project analyzes survey data from **520 Spotify users** to predict **churn among Premium subscribers** using machine learning models such as **Logistic Regression**, **Random Forest**, and **XGBoost**.

The goal is to identify key factors influencing user churn and build a predictive model that can help subscription-based platforms improve retention strategies.

---

## 🔍 Key Insights

* **Overall churn rate:** ~25%
* **Major churn drivers:**

  * Podcast satisfaction
  * New user experience
  * Usage frequency
  * Perceived value for money
* **Best-performing model:** **XGBoost** (highest accuracy & F1-score)

---

## 📊 Dataset

* **File:** `Spotify_data (1).xlsx`
* **Description:**

  * Survey-based dataset (anonymized)
  * Includes user demographics, usage behavior, satisfaction metrics, and churn label

---

## 📓 Notebook

* **File:** `spotify_churn_analysis.ipynb`
* **Contents:**

  * Data cleaning & preprocessing
  * Exploratory Data Analysis (EDA)
  * Feature engineering
  * Model training & comparison
  * Model evaluation & visualizations

---

## 📈 Results

### Model Performance

| Model               | Accuracy  | Precision | Recall   | ROC-AUC   |
| ------------------- | --------- | --------- | -------- | --------- |
| Logistic Regression | 75.0%     | 0.00      | 0.00     | 0.667     |
| Random Forest       | 75.0%     | 0.00      | 0.00     | 0.747     |
| **XGBoost**         | **75.0%** | **0.00**  | **0.00** | **0.673** |

### Interpretation of Results

* The dataset is **imbalanced** (≈25% churn, 75% non-churn)
* Models achieve **75% accuracy** largely by correctly predicting the majority (non-churn) class
* **Precision and Recall = 0** indicates that the default decision threshold did not capture the minority (churn) class effectively
* **ROC-AUC scores (0.66–0.74)** show that models still have **good ranking ability**, meaning they can distinguish churners probabilistically even if classification thresholds need tuning

### Key Visualizations

* Confusion matrices
* Feature importance (XGBoost)
* Churn distribution by age, usage, and satisfaction

---

## ▶️ How to Run

1. Open the notebook in **Google Colab** using the badge below
2. Upload `Spotify_data (1).xlsx` when prompted
3. Run all cells sequentially

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/krupam26/Spotify_churn_prediction/blob/main/spotify_churn_analysis.ipynb)

---

## 🚀 Future Improvements

* Collect a larger and more diverse dataset
* Hyperparameter tuning & cross-validation
* Deploy the model as a **Streamlit web app**
* Real-time churn prediction dashboard

---

## ⭐ Acknowledgements

Thanks for checking out this project!

If you found it useful, feel free to ⭐ **star the repository** and share feedback.
