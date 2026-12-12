# 🩺 Diabetes Risk Prediction Using Machine Learning

## 📌 Project Overview

This project predicts whether a patient has diabetes from basic health and lifestyle indicators, using supervised classification algorithms.

The goal is to explore how routine measurements such as HbA1c and blood glucose can help flag patients for early screening.

## 🎯 Project Objective

- Build a classification model that predicts diabetes (`1`) or no diabetes (`0`).
- Train and compare five Machine Learning algorithms.
- Select the best model using accuracy, precision, recall and F1-score on unseen data.
- Make a prediction for new patient data.

## 📂 Dataset Description

- **File:** `diabetes_prediction_dataset.csv`
- **Records:** 100,000 patients
- **Columns:** 9 (8 input features + target)
- **Missing Values:** None
- **Duplicate Rows:** 3,854 (removed, leaving 96,146 rows)

### Input Features (X)

| Group | Features |
| --- | --- |
| Demographics | gender, age |
| Medical history | hypertension, heart_disease |
| Lifestyle and body | smoking_history, bmi |
| Blood measures | HbA1c_level, blood_glucose_level |

### Target Variable (y)

**diabetes**: `0` = No, `1` = Yes

## 🛠️ Methodology

1. **Data Loading and Inspection:** Checked shape, columns, data types and missing values.
2. **Data Cleaning:** Removed duplicate rows.
3. **Encoding:** Label-encoded `gender` and `smoking_history`.
4. **Feature Scaling:** Applied `StandardScaler` to the input features.
5. **Train-Test Split:** 80% training (76,916) and 20% testing (19,230), `random_state=10`.
6. **Model Building:** Trained five classification algorithms.
7. **Model Evaluation:** Compared scores and confusion matrices on the test set.
8. **New Data Prediction:** Used the Random Forest model on a new record.

## 🤖 Applied Machine Learning Algorithms

| Algorithm | Settings Used |
| --- | --- |
| Logistic Regression | Default settings |
| Decision Tree | `max_depth=9` |
| Random Forest | `n_estimators=60`, `max_depth=7` |
| K-Nearest Neighbors | `n_neighbors=6` |
| Support Vector Classifier | Linear kernel, `C=1` |

## 📊 Model Evaluation and Results

Precision, recall and F1-score are for the diabetic class (1,718 test cases).

| Algorithm | Training Accuracy | Testing Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- |
| Random Forest | 97.08% | **97.05%** | 1.00 | 0.67 | 0.80 |
| Decision Tree | 97.12% | 97.03% | 0.97 | 0.69 | **0.81** |
| K-Nearest Neighbors | 96.63% | 95.99% | 0.94 | 0.59 | 0.72 |
| Support Vector Classifier | 95.96% | 95.91% | 0.92 | 0.60 | 0.72 |
| Logistic Regression | 95.91% | 95.80% | 0.87 | 0.62 | 0.73 |

### 🏆 Best Performing Model

**Random Forest** had the highest testing accuracy (97.05%). **Decision Tree** was almost equal and caught more diabetic patients, with the best recall and F1-score. For screening, where missed cases matter, Decision Tree is the stronger choice among these settings.

**Random Forest confusion matrix:**

| | Predicted No | Predicted Yes |
| --- | --- | --- |
| **Actual No** | 17,512 | 0 |
| **Actual Yes** | 567 | 1,151 |

## 💡 Key Findings

- All five models scored above 95% accuracy.
- Accuracy alone is misleading here, because only 8.8% of training records are diabetic.
- Recall is the weak point: the models miss about 31% to 41% of diabetic patients.

## 🔧 Limitations and Future Work

- Handle class imbalance, for example with SMOTE on the training data or class weights.
- Tune hyperparameters with recall as a target.
- Fit the scaler on the training data only, after the split.
- This is a learning project and is not a medical diagnosis tool.

## 🧰 Tools and Technologies

- **Language:** Python
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries:** Pandas, Scikit-learn, Seaborn

## ▶️ How to Run

1. Clone or download this repository.
2. Install the libraries:

   ```bash
   pip install pandas scikit-learn seaborn
   ```

3. Place `diabetes_prediction_dataset.csv` in the same folder as the notebook.
4. Update the file path in the `pd.read_csv()` line.
5. Run all cells in order.

## 🚀 Conclusion

Five models were compared for diabetes prediction. Random Forest and Decision Tree performed best at about 97% accuracy. Improving recall for diabetic patients is the main next step.

---

## 👩‍💻 Author

**Farsana**

Machine Learning Project

---

⭐ If you find this project interesting, feel free to explore the repository!
