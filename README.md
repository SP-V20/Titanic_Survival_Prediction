# 🚢 Titanic Survival Predictor

An AI model that predicts whether a passenger would have survived the Titanic disaster based on key features like passenger class, gender, and age.

---

## 📌 Project Overview

The sinking of the Titanic is one of history's most tragic disasters. This project uses **Machine Learning** to analyze passenger data and predict survival outcomes — revealing patterns like how gender and class affected survival chances.

---
## 📁 Project Structure

```
titanic-predictor/
│
├── titanic-predictor.ipynb   # Main Jupyter notebook
└── README.md                 # Project documentation
```

---

## 📊 Dataset

- **Source:** [Titanic Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)
- **Rows:** 891 passengers
- **Columns:** 12 features (Age, Sex, Pclass, Survived, etc.)

---

## 🛠️ Technologies Used

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading and manipulation |
| Matplotlib | Data visualization |
| Scikit-learn | Building and evaluating ML model |
| KaggleHub | Downloading dataset directly from Kaggle |
| Jupyter Notebook | Development environment |

---

## 🔍 What the Code Does

### 1. Load Data
Downloads the Titanic dataset directly from Kaggle using `kagglehub` — no manual CSV download needed.

### 2. Data Cleaning
- Filled missing `Age` values with the median age
- Converted `Sex` column from text (`male`/`female`) to numbers (`0`/`1`) so the model can process it

### 3. Visualization
Bar chart showing the number of male vs female passengers on the Titanic.

### 4. Model Training
- **Features used:** Passenger Class (`Pclass`), Gender (`Sex`), Age (`Age`)
- **Target:** `Survived` (0 = Did not survive, 1 = Survived)
- **Algorithm:** Random Forest Classifier
- **Split:** 70% training data, 30% testing data

---

## 📈 Results

- ✅ Model trained successfully on Titanic passenger data
- 📊 Predictions made on unseen test data
- 🔍 Key insight: Gender and passenger class were strong predictors of survival

---

## 💡 Key Insights Found

- Female passengers had significantly higher survival rates
- First class passengers survived more than second and third class
- Age played a role — children had higher survival priority

---

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/your-username/titanic-predictor.git
cd titanic-predictor
```

2. Install dependencies:
```bash
pip3 install kagglehub pandas matplotlib scikit-learn jupyter
```

3. Set up Kaggle credentials:
```bash
export KAGGLE_USERNAME="your_username"
export KAGGLE_KEY="your_api_key"
```

4. Launch Jupyter Notebook:
```bash
jupyter notebook
```

5. Open `titanic-predictor.ipynb` and run all cells

---


## 🌱 What I Learned

- Loading and cleaning real-world data with **pandas**
- Handling missing values using median imputation
- Encoding categorical data (text → numbers)
- Visualizing data with **matplotlib**
- Building a classification model with **Random Forest**
- Evaluating model performance with accuracy score


## 👤 Author

- GitHub: [SP-V20](https://github.com/SP-V20)
