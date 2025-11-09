# 🛡️ Online Payment Fraud Detection using Machine Learning

An intelligent fraud detection system for online financial transactions. This project uses traditional machine learning models to detect fraudulent payments based on real-world inspired datasets. Built and tested in **Python**, **Google Colab**, and integrated with **GitHub**.

---

## 📌 Project Overview

Online payments are growing rapidly in the modern digital landscape. However, with this growth comes increased risk of fraud. This project demonstrates a practical machine learning pipeline to detect such fraudulent transactions.

The model is trained on a simulated transactional dataset with over **6 million rows**. The goal is to distinguish between **legitimate** and **fraudulent** payments using various features like transaction type, amount, and account balances.

---

## 📊 Dataset

- Source: [Online Payment Fraud Detection Dataset](https://www.kaggle.com/datasets)
- Size: ~6.3 million rows, 10+ attributes
- Target Variable: `isFraud`  
  - `0` — Legitimate transaction  
  - `1` — Fraudulent transaction

> Note: The column `isFlaggedFraud` was dropped as it offers little predictive value.

---

## 🧠 Machine Learning Models Used

| Model              | Key Feature                            |
|--------------------|----------------------------------------|
| RandomForest       | Handles imbalance using class weights  |
| Naïve Bayes        | Fast baseline model                    |
| XGBoost / LightGBM | (Optional) High-performance ensemble   |

Performance is evaluated using:
- Precision, Recall
- F1-Score
- AUC-ROC
- Confusion Matrix

> Special emphasis on **Recall** to avoid false negatives (i.e., undetected frauds).

---

## ⚙️ Features

- Data loading from Google Drive or Kaggle
- Exploratory Data Analysis (EDA) with visualizations
- Preprocessing: Cleaning, label encoding, feature engineering
- Model training and evaluation
- Class imbalance handling (SMOTE, weights, etc.)
- Ready to extend with explainability (e.g. SHAP)

---

## 🚀 Getting Started

### 1. Clone this repository
```bash
git clone https://github.com/yourusername/online-payment-fraud-detection-ml.git
2. Install dependencies
bash
Copy code
pip install -r requirements.txt
3. Run the notebook on Google Colab or Jupyter
Upload or open fraud_detection_notebook.ipynb

Ensure dataset path is correctly set in code

🧩 Folder Structure
cpp
Copy code
📁 online-payment-fraud-detection-ml
│
├── 📝 README.md
├── 📘 fraud_detection_notebook.ipynb
├── 📊 onlinefraud.csv (optional dataset)
├── 📄 requirements.txt
└── 📁 models/ (optional model weights)
🔮 Future Enhancements
✅ Add real-time stream processing (Kafka)

✅ Use XAI tools like SHAP/Grad-CAM

🔲 Deploy as REST API using FastAPI / Flask

🔲 Build web dashboard using Streamlit

👨‍💻 Author
[Your Name]
Student | AI/ML Enthusiast
Contact: [youremail@example.com]
GitHub: https://github.com/yourusername
