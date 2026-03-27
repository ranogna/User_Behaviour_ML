# E-commerce User Behavior Analysis using Machine Learning

## 📌 Objective
To analyze user behavior on an e-commerce platform and predict purchase intent using machine learning techniques.

---

## 📊 Dataset
- Source: Kaggle E-commerce Events Dataset
- Contains user interactions such as:
  - view
  - cart
  - purchase

---

## ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering (Session-based)
4. Model Building
5. Evaluation

---

## 🧠 Feature Engineering

Converted raw event-level data into session-level features:

- total_events → number of actions in a session  
- total_spent → total money spent  
- unique_products → number of distinct products  
- is_purchase → target variable  

---

## 🤖 Models Used

- Logistic Regression
- Decision Tree (optional)
- Random Forest (optional)

---

## 📈 Output

- Predicts whether a user session will result in a purchase
- Handles real-world imbalanced dataset

---

## 🚀 Key Difference from Existing Systems

- Uses **session-level feature engineering**
- Focuses on **behavior patterns instead of raw clicks**
- Converts raw logs into structured ML-ready dataset

---

## 🛠️ Tools Used

- Python
- Pandas, NumPy
- Scikit-learn
- Jupyter Notebook

---

##Note

Dataset is not uploaded due to large size.  
Use Kaggle dataset to run this project locally.