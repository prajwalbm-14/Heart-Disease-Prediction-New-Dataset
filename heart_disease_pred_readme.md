# 🫀 Heart Disease Prediction Using Machine Learning

## 📘 Project Overview
This project aims to predict the likelihood of heart disease in patients using machine learning techniques. By analyzing health parameters such as age, cholesterol, blood pressure, and heart rate, the system identifies individuals at risk of developing heart disease. The goal is to assist healthcare professionals in making faster and more accurate diagnostic decisions.

---

## 🚀 Features
- Data preprocessing and feature engineering for accurate predictions.
- Comparison of multiple ML algorithms: Logistic Regression, Random Forest, XGBoost, LightGBM, and Gradient Boosting.
- Hyperparameter tuning using RandomizedSearchCV for performance optimization.
- Model evaluation using metrics such as Accuracy, Precision, Recall, F1-score, and ROC-AUC.
- Visualization tools for confusion matrix and performance metrics.

---

## 🧩 Algorithms Used
1. Logistic Regression  
2. Random Forest Classifier  
3. XGBoost Classifier  
4. LightGBM Classifier  
5. Gradient Boosting Classifier  

Gradient Boosting achieved the highest accuracy of **0.9444**, making it the most effective model for heart disease prediction.

---

## 🧠 Dataset
The dataset includes 180 records with 14 features, such as:
- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Serum Cholesterol
- Fasting Blood Sugar
- Resting ECG Results
- Max Heart Rate Achieved
- Exercise Induced Angina
- Oldpeak (ST Depression)
- Slope of ST Segment
- Number of Major Vessels
- Thalassemia Test Result
- Heart Disease Present (Target)

All features were preprocessed, scaled, and encoded before model training.

---

## ⚙️ Model Training and Evaluation
- Data was split into **80% training** and **20% testing** sets.
- Hyperparameter tuning was performed using **RandomizedSearchCV** with **StratifiedKFold cross-validation**.
- Performance metrics were calculated for each model.

| Model | Accuracy |
|:----------------------|:-----------:|
| Gradient Boosting | 0.9444 |
| XGBoost | 0.8889 |
| LightGBM | 0.8887 |
| Random Forest | 0.8611 |
| Logistic Regression | 0.8333 |

---

## 📊 Confusion Matrix Example
```python
from sklearn.metrics import confusion_matrix, ConfusionMatrixDisplay
import matplotlib.pyplot as plt

y_pred = best_model.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=['No Heart Disease', 'Heart Disease'])
disp.plot(cmap='Blues', values_format='d')
plt.title("Confusion Matrix - Heart Disease Prediction")
plt.show()
```

---

## 💾 Project Files
- `Heart_disease_prediction_updated_new.ipynb` – Main Jupyter Notebook containing full implementation.
- `requirements.txt` – Python dependencies list.
- `README.md` – Project overview and documentation.

---

## 🧰 Technologies Used
- Python 3.10+
- Scikit-learn
- XGBoost
- LightGBM
- Matplotlib
- Pandas & NumPy

---

## 🏁 Conclusion
This project successfully demonstrates how machine learning can be applied in the healthcare domain to predict heart disease with high accuracy. Gradient Boosting proved to be the best-performing model. The approach can be extended further using deep learning or integrated into a web application for real-time diagnosis support.

---

## 📬 Author
**Prajwal B.M**  
Heart Disease Prediction – Machine Learning Project  
