# 🚢 Titanic Survival Prediction

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:0c4a6e,70:0369a1,100:38bdf8&height=220&section=header&text=TITANIC%20SURVIVAL&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=A%20Machine%20Learning%20Classification%20Project&descSize=16&descAlignY=60" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=600&size=17&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Exploring+the+Titanic+Disaster;Predicting+Passenger+Survival;Machine+Learning+%7C+Classification;Learning+From+Historical+Data" alt="Typing SVG"/>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

<br/>

![Machine Learning](https://img.shields.io/badge/Machine-Learning-0EA5E9?style=flat-square)
![Classification](https://img.shields.io/badge/Classification-1D4ED8?style=flat-square)
![CodSoft](https://img.shields.io/badge/CodSoft-Internship-334155?style=flat-square)

<br/>

<sub>🌊 A JOURNEY THROUGH DATA, PREDICTION & MACHINE LEARNING ❄️</sub>

</div>

---

## 🌊 Project Overview

The sinking of the RMS Titanic is one of the most infamous maritime disasters in history.

This project uses passenger information such as age, gender, ticket class, and fare to develop a **Machine Learning classification model** that predicts whether a passenger survived or not.

Developed as **Task 1 of the CodSoft Data Science Internship**, this project explores historical passenger data and applies different classification algorithms to identify survival patterns.

---

## 🎯 Project Objective

- Analyze Titanic passenger information.
- Identify factors associated with passenger survival.
- Perform data cleaning and preprocessing.
- Build Machine Learning classification models.
- Compare model performance using accuracy.
- Identify the best-performing prediction model.

---

## 📁 Dataset Information

**Dataset:** Titanic-Dataset.csv

**Source:** [Kaggle – Titanic Dataset](https://www.kaggle.com/competitions/titanic/data)

<details>
<summary>📊 Dataset Overview</summary>

| Property | Details |
|---|---|
| Total Records | 891 |
| Total Columns | 12 |
| Target Variable | Survived |
| Problem Type | Binary Classification |
| Missing Values | Present in selected columns |

</details>

### Dataset Features

| Column | Description |
|---|---|
| `PassengerId` | Unique passenger ID |
| `Survived` | 0 = No, 1 = Yes |
| `Pclass` | Ticket class (1st, 2nd, 3rd) |
| `Name` | Passenger name |
| `Sex` | Passenger gender |
| `Age` | Passenger age |
| `SibSp` | Siblings/spouses aboard |
| `Parch` | Parents/children aboard |
| `Ticket` | Ticket number |
| `Fare` | Passenger fare |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation (C, Q, S) |

---

## 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |

</div>

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jahangir-zahid/titanic-survival-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd titanic-survival-prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4. Run the Python Script

```bash
python titanic_survival_prediction.py
```

---

## 🔄 Machine Learning Workflow

```text
          🚢 TITANIC DATASET
                  │
                  ▼
          Load Dataset
                  │
                  ▼
        Data Exploration
                  │
                  ▼
        Data Preprocessing
       (Missing Values & Encoding)
                  │
                  ▼
       Exploratory Data Analysis
                  │
                  ▼
          Train-Test Split
             (80/20)
                  │
                  ▼
          Model Training
                  │
          ┌───────┼────────┐
          ▼       ▼        ▼
        Logistic Decision Random
       Regression Tree    Forest
          │       │        │
          └───────┼────────┘
                  ▼
         Model Evaluation
                  │
                  ▼
          Model Comparison
                  │
                  ▼
          🏆 Best Model
```

---

## 🤖 Machine Learning Models & Results

Three classification algorithms were implemented and evaluated.

| Machine Learning Model | Accuracy |
|---|---:|
| Logistic Regression | 81.01% |
| Decision Tree | 78.21% |
| **Random Forest 🏆** | **82.12%** |

### 🏆 Best Performing Model

**Random Forest Classifier — 82.12% Accuracy**

Among the three evaluated models, Random Forest achieved the highest accuracy on the test dataset.

It was selected as the best-performing model based on the reported accuracy results.

---

## 📊 Data Visualizations

The project includes multiple visualizations to understand passenger survival patterns and model performance.

### 1. Exploratory Data Analysis (EDA)

- Survival count distribution.
- Survival rate by gender.
- Age distribution by survival status.

### 2. Confusion Matrix

Evaluates the Random Forest model's predictions by comparing actual and predicted survival outcomes.

### 3. Feature Importance

Identifies which passenger features contributed most to the Random Forest model's predictions.

| Rank | Feature | Importance |
|---|---|---|
| 🥇 1 | Sex | Highest |
| 🥈 2 | Fare | High |
| 🥉 3 | Age | Medium |
| 4 | Pclass | Medium |

---

## 💡 Key Findings

- **Gender:** Female passengers had significantly higher survival rates.
- **Passenger Class:** First-class passengers generally had better survival chances.
- **Fare:** Passenger fare showed a relationship with survival outcomes.
- **Age:** Children generally had higher survival rates.
- **Model Performance:** Random Forest achieved the highest accuracy among the evaluated models.

---

## 📂 Project Structure

```text
titanic-survival-prediction/
│
├── Titanic-Dataset.csv
│
├── titanic_survival_prediction.py
│
├── eda_plots.png
│
├── confusion_matrix.png
│
├── feature_importance.png
│
└── README.md
```

---

## 📸 Project Visualizations

Add your generated charts here to make the repository more visually engaging.

### EDA Plots

![EDA Visualization](eda_plots.png)

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

### Feature Importance

![Feature Importance](feature_importance.png)

---

## 📚 What I Learned

Through this project, I gained practical experience in:

- Understanding and exploring real-world datasets.
- Handling missing values and categorical variables.
- Performing Exploratory Data Analysis.
- Implementing classification algorithms.
- Training and evaluating Machine Learning models.
- Comparing model performance.
- Understanding feature importance and prediction results.

---

## 🏁 Conclusion

This Titanic Survival Prediction project demonstrates how Machine Learning can be applied to historical passenger data to identify patterns and predict survival outcomes.

By implementing Logistic Regression, Decision Tree, and Random Forest classifiers, the project provided practical experience in the complete Machine Learning workflow, from data preprocessing to model evaluation.

It was an important step in strengthening my foundation in Data Science and Machine Learning.

---

## 👨‍💻 Developer

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=700&size=26&pause=1000&color=38BDF8&center=true&vCenter=true&width=400&lines=JAHANGIR+ALI" alt="Developer"/>

**Data Science Enthusiast | Aspiring Machine Learning Engineer**

Building intelligent solutions, exploring data, and learning Machine Learning through practical projects.

<br/>

<a href="https://github.com/jahangir-zahid">
<img src="https://img.shields.io/badge/GitHub-jahangir--zahid-0f172a?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/jahangir-ali-51b8a036b/">
<img src="https://img.shields.io/badge/LinkedIn-Jahangir%20Ali-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,40:0369a1,75:0c4a6e,100:020617&height=140&section=footer" width="100%"/>

**🚢 Explore the Past. Analyze the Data. Predict the Future.**

*Made with ❤️ by Jahangir Ali*

⭐ If you found this project interesting, consider giving it a star!

</div>
