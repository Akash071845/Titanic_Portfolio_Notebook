# 🚢 Titanic Survival Prediction

### 🧭 Project Overview
This project predicts whether a passenger survived the Titanic disaster using classic machine learning models.  
By analyzing patterns in passenger data such as age, gender, class, and fare, the model aims to identify key factors influencing survival outcomes.

---

### 📂 Dataset
- **Dataset:** [Kaggle Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)
- **Features include:**
  - `Pclass` (Passenger class)
  - `Sex`, `Age`, `Fare`, `Embarked`
  - `SibSp`, `Parch` (Family relations)
- Cleaned missing data and encoded categorical variables.

---

### 🧰 Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  

---

### ⚙️ Model Development
- **Exploratory Data Analysis (EDA)**: Visualized survival distribution by gender, class, and age.  
- **Preprocessing:**
  - Handled missing values using median and mode imputation.  
  - Encoded categorical data using `LabelEncoder` and `OneHotEncoder`.  
  - Normalized numerical columns for model consistency.  
- **Model Training:**
  - Implemented **Logistic Regression**, **Random Forest**, and **Support Vector Machine (SVM)**.
  - Tuned hyperparameters using GridSearchCV.

---

### 📈 Results
- Best performing model: **Random Forest Classifier**
- Achieved **~83% accuracy** on test data.
- Evaluated using:
  - Confusion Matrix  
  - Precision, Recall, F1-score  
  - ROC-AUC Curve  

---

### 📊 Visualizations
- Survival rate by gender and class  
- Correlation heatmap  
- Feature importance chart  

---

