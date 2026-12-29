# 🧠 AI Student Burnout Risk Predictor

## Research question

Can study habits, sleep and other survey features distinguish students with different burnout labels? This exploratory classification project compares three models on a student mental health dataset.

> **Main finding**  
> The reported ROC-AUC of approximately 0.50 indicates chance-level ranking. The reported 66% accuracy alone does not establish useful predictive performance. This experiment should not guide decisions about individual students.

---

## 📊 Dataset Details

- Dataset: Student Mental Health Dataset  
- Total Records: 150,000+  
- Features: 25+  
- Target Variable: Burnout Level  

Key features include:

- Daily Study Hours  
- Sleep Hours  
- Screen Time  
- Anxiety Score  
- Depression Score  
- Academic Pressure  
- Attendance Percentage  
- CGPA  

---

## 🛠 Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Imbalanced-learn (SMOTE)  
- Joblib  

---

## ⚙️ Machine Learning Workflow

The following steps were performed:

1. Data Cleaning  
2. Feature Engineering  
3. Handling Class Imbalance using SMOTE  
4. Model Training using:
   - Logistic Regression  
   - Random Forest  
   - Gradient Boosting  
5. Threshold Optimization  
6. Model Evaluation  

---

## 📈 Model Performance

Key evaluation results:

- Accuracy: ~66%  
- ROC-AUC Score: ~0.50  
- Precision & Recall Analysis performed  
- Confusion Matrix generated  

---

## How to interpret the results

A model can achieve high accuracy on an imbalanced dataset by predicting the majority class. Compare each model against that baseline on the same split. Report the number of positive examples, precision and recall alongside accuracy.

---

## 💾 Saved Model Files

The trained model is saved using:

- `burnout_final_model.pkl`
- `model_features.pkl`

These files allow future prediction without retraining.

---

## 🚀 Future Improvements

1. Document dataset provenance, class counts and the rule used to define the target.
2. Split before preprocessing and apply SMOTE only inside training folds.
3. Select thresholds on validation data and evaluate once on the held-out test set.

---

## 👨‍💻 Author

**Kalyan Reddy**  
Aspiring AI & Data Science Engineer  
Passionate about solving real-world problems using AI.
