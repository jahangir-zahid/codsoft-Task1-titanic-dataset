# 🚢 Titanic Survival Prediction

A machine learning project that predicts whether a passenger on the Titanic survived or not, built as **Task 1** of the CodSoft Data Science Internship.

---

## 📌 Project Overview

The sinking of the Titanic is one of the most infamous shipwrecks in history. This project uses passenger data (age, gender, ticket class, fare, etc.) to build a classification model that predicts survival outcomes.

---

## 📁 Dataset

- **File:** `Titanic-Dataset.csv`
- **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/competitions/titanic/data)
- **Shape:** 891 rows × 12 columns

| Column | Description |
|---|---|
| `PassengerId` | Unique ID for each passenger |
| `Survived` | 0 = No, 1 = Yes (Target variable) |
| `Pclass` | Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd) |
| `Name` | Passenger name |
| `Sex` | Gender |
| `Age` | Age in years |
| `SibSp` | No. of siblings/spouses aboard |
| `Parch` | No. of parents/children aboard |
| `Ticket` | Ticket number |
| `Fare` | Passenger fare |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation (C, Q, S) |

---

## 🛠️ Technologies Used

- **Python 3**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning models

---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/your-username/titanic-survival-prediction.git
cd titanic-survival-prediction
```

2. **Install required libraries**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. **Run the script**
```bash
python titanic_survival_prediction.py
```

---

## 🔄 Project Workflow

```
1. Load Dataset
      ↓
2. Explore & Clean Data (handle missing values, encode categories)
      ↓
3. Exploratory Data Analysis (EDA)
      ↓
4. Split Data (80% Train / 20% Test)
      ↓
5. Train Models (Logistic Regression, Decision Tree, Random Forest)
      ↓
6. Evaluate & Compare Models
      ↓
7. Save Output Charts
```

---

## 🤖 Models Used & Results

| Model | Accuracy |
|---|---|
| Logistic Regression | 81.01% |
| Decision Tree | 78.21% |
| **Random Forest** ✅ | **82.12%** |

> 🏆 **Random Forest** performed best with **82.12% accuracy**

---

## 📊 Output Charts

### 1. EDA Plots
- Survival count distribution
- Survival rate by gender
- Age distribution by survival

### 2. Confusion Matrix
Shows how well the best model (Random Forest) predicted survivors vs non-survivors.

### 3. Feature Importance
Shows which features influenced survival the most.

| Rank | Feature | Importance |
|---|---|---|
| 1 | Sex | Highest |
| 2 | Fare | High |
| 3 | Age | Medium |
| 4 | Pclass | Medium |

---

## 💡 Key Findings

- **Gender** was the most important survival factor — females survived at much higher rates
- **Fare & Pclass** indicate that higher-class passengers had better survival chances
- **Age** also played a role — children had higher survival rates

---

## 📂 Project Structure

```
titanic-survival-prediction/
│
├── Titanic-Dataset.csv                 # Dataset
├── titanic_survival_prediction.py      # Main Python script
├── eda_plots.png                       # EDA visualization
├── confusion_matrix.png                # Confusion matrix chart
├── feature_importance.png              # Feature importance chart
└── README.md                           # Project documentation
```

---

## 🙋‍♂️ Author

**Your Name**
- GitHub: [@Jahangir Ali](https://github.com/jahangir-zahid)
- LinkedIn: [Jahangir Ali](https://www.linkedin.com/in/jahangir-ali-51b8a036b/)

---

⭐ If you found this project helpful, please give it a star!
