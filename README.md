# Home Credit Default Risk Prediction

## 📌 Deskripsi Proyek

Proyek ini bertujuan membangun model Machine Learning untuk memprediksi risiko gagal bayar nasabah Home Credit berdasarkan data historis.

## 🎯 Tujuan

- Melakukan Exploratory Data Analysis (EDA)
- Membersihkan dan memproses data
- Membangun model Machine Learning
- Membandingkan Logistic Regression dan XGBoost
- Melakukan Hyperparameter Tuning
- Memberikan rekomendasi bisnis

## 📂 Dataset

Dataset menggunakan Home Credit Default Risk.

File utama:

- application_train.csv
- bureau.csv
- bureau_balance.csv
- previous_application.csv
- POS_CASH_balance.csv
- credit_card_balance.csv
- installments_payments.csv

## 🤖 Model

- Logistic Regression
- XGBoost
- XGBoost + Hyperparameter Tuning

## 📊 Evaluasi

| Model | ROC-AUC |
|---------|--------|
| Logistic Regression | 0.7437 |
| XGBoost | 0.7475 |
| XGBoost + Tuning | **0.7580** |

## 💡 Hasil

Model terbaik adalah **XGBoost dengan Hyperparameter Tuning** berdasarkan nilai ROC-AUC.

## 📁 Struktur Project

...