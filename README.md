# ❤️ Heart Disease Detection Using Machine Learning

## 📌 Internship Project – HexSoftwares

This project is developed as part of my **Machine Learning Internship at HexSoftwares**. The objective of this project is to build a reliable and interpretable machine learning model that can predict the likelihood of heart disease using clinical and medical parameters.

---

## 🧠 Problem Statement

Heart disease is one of the leading causes of death worldwide. Early detection plays a crucial role in preventing severe cardiac conditions. By leveraging machine learning techniques, this project aims to assist healthcare professionals in identifying patients at risk based on medical data.

---

## 📊 Dataset

* **Source:** Kaggle Heart Disease Dataset
* **Total Records:** 1026 patients
* **Features:** 13 medical attributes + 1 target variable

### Key Features:

* Age
* Sex
* Chest Pain Type (cp)
* Resting Blood Pressure (trestbps)
* Cholesterol Level (chol)
* Fasting Blood Sugar (fbs)
* Resting ECG (restecg)
* Maximum Heart Rate Achieved (thalach)
* Exercise Induced Angina (exang)
* ST Depression (oldpeak)
* Slope of ST Segment (slope)
* Number of Major Vessels (ca)
* Thalassemia (thal)

**Target Variable:**

* `0` → No Heart Disease
* `1` → Heart Disease

---

## ⚙️ Machine Learning Approach

### Model Used: **Logistic Regression**

Logistic Regression was chosen as the baseline model due to:

* Binary classification nature of the problem
* High interpretability (important in medical applications)
* Probability-based output for risk assessment
* Reliable performance on small-to-medium healthcare datasets

---

## 🔬 Model Pipeline

1. Data Loading & Exploration
2. Data Quality Checks (Missing values & duplicates)
3. Feature Scaling using StandardScaler
4. Stratified Train-Test Split
5. Model Training (Logistic Regression)
6. Model Evaluation
7. Cross-Validation
8. **Custom Patient Prediction (Real-World Simulation)**

---

## 📈 Model Performance

* **Test Accuracy:** ~81%
* **Cross-Validation Mean Accuracy:** ~85%

These results indicate a stable and reliable model without data leakage or overfitting.

---

## 🧪 ⭐ Custom Patient Prediction (Key Highlight)

One of the most important aspects of this project is the **custom patient prediction feature**, which simulates real-world usage.

### 🔹 How it works:

* After training the model, a new patient’s medical data is manually provided
* The model predicts:

  * Presence or absence of heart disease
  * Probability (%) of heart disease occurrence

### 🔹 Example Output:

```
Heart Disease Probability: 2.08%
No Heart Disease Detected
```

This demonstrates how the model can assist doctors or healthcare systems in assessing individual patient risk rather than relying only on historical data.

---

## 🩺 Medical Significance

* Emphasizes **recall and patient safety** over inflated accuracy
* Avoids false confidence by using proper validation techniques
* Designed for decision-support, not blind automation

---

## 🛠️ Technologies Used

* Python
* Pandas & NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

---

## 📌 Conclusion

This project demonstrates a complete and professional machine learning pipeline for heart disease prediction. By combining proper evaluation techniques with real-world custom patient simulation, the model provides meaningful and interpretable results suitable for healthcare-related decision support systems.

---

## 🔗 Author

**Muhammad Nabeel**
Machine Learning Intern – HexSoftwares
