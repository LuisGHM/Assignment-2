# 🚢 Titanic - Machine Learning from Disaster

[![Kaggle Score](https://img.shields.io/badge/Kaggle%20Score-0.78229-blue)](https://www.kaggle.com/c/titanic)
[![Python](https://img.shields.io/badge/Python-3.x-green)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange)](https://scikit-learn.org/)

Solution for Kaggle's [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic) competition, one of the most popular beginner competitions in Data Science and Machine Learning.

## 📋 About the Project

The challenge is to predict whether a Titanic passenger survived based on features like age, gender, ticket class, family aboard, etc. It's a classic **binary classification** problem.

### 🎯 Objective
Build a machine learning model capable of predicting passenger survival based on available features.

## 📊 Dataset

The dataset contains information about Titanic passengers:

- **train.csv**: Training data (891 passengers)
- **test.csv**: Test data (418 passengers)
- **gender_submission.csv**: Sample submission

### 🔍 Main Features
- `Pclass`: Ticket class (1st, 2nd, 3rd)
- `Sex`: Passenger gender
- `Age`: Age
- `SibSp`: Number of siblings/spouses aboard
- `Parch`: Number of parents/children aboard
- `Fare`: Ticket fare
- `Embarked`: Port of embarkation (C, Q, S)
- `Cabin`: Cabin number

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning
  - `LogisticRegression`
  - `SVC` (Support Vector Machine)
  - `ColumnTransformer`, `Pipeline`
  - `OneHotEncoder`, `StandardScaler`
- **Jupyter Notebook**: Interactive development

## 📁 Project Structure

```
titanic-kaggle/
│
├── main.ipynb                          # Main notebook
├── titanic/                            # Data folder
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
├── submission_svm_baseline.csv         # Generated submission file
└── README.md
```

## 🔄 Machine Learning Pipeline

### 1. **Exploratory Data Analysis**
- Data structure verification
- Missing values identification
- Data types analysis

### 2. **Preprocessing**
- **Feature Engineering**: Created `has_cabin` binary variable
- **Missing Values Treatment**:
  - `Age`: Filled with median
  - `Embarked`: Filled with mode
  - `Fare`: Filled with median
- **Removal**: Original `Cabin` column removed

### 3. **Data Preparation**
- **Categorical Features**: `Sex`, `Embarked`
- **Numerical Features**: `Pclass`, `Age`, `SibSp`, `Parch`, `Fare`, `has_cabin`
- **Encoding**: OneHotEncoder for categorical
- **Scaling**: StandardScaler for numerical

### 4. **Implemented Models**

#### 🎯 Logistic Regression
- **Validation Set Accuracy**: ~81%
- Simple and interpretable baseline model

#### 🎯 Support Vector Machine (SVM)
- **Kernel**: RBF
- **Parameters**: C=1.0, gamma='scale'
- Model used for final submission

## 📈 Results

| Model | Local Validation Accuracy | Kaggle Score |
|-------|---------------------------|--------------|
| Logistic Regression | ~81.0% | - |
| SVM (RBF) | - | **0.78229** |

### 📊 Kaggle Performance
- **Public Score**: 0.78229
- **Position**: Top ~30-40% (approximately)
- **Solid baseline** for future improvements

## 🚀 How to Run

1. **Clone the repository**:
```bash
git clone https://github.com/your-username/titanic-kaggle.git
cd titanic-kaggle
```

2. **Install dependencies**:
```bash
pip install pandas scikit-learn jupyter
```

3. **Run the notebook**:
```bash
jupyter notebook main.ipynb
```

4. **Download Kaggle data** and place in `titanic/` folder

## 📤 Submission

The `submission_svm_baseline.csv` file contains predictions in Kaggle's required format:
```csv
PassengerId,Survived
892,0
893,1
894,0
...
```

## 🎓 Learnings

This project demonstrates:
- **Exploratory data analysis** of structured data
- Basic **feature engineering**
- **ML pipelines** with scikit-learn
- **Missing data treatment**
- **Model comparison**
- **Competition preparation** for Kaggle

### 💡 Key Insights
- **Validation vs Kaggle Gap**: Local score (~81%) vs Kaggle (78.2%) - common due to data distribution differences
- **Overfitting vs Underfitting**: Important to balance model complexity
- **Feature Engineering**: Creating `has_cabin` proved to be a useful feature

## 🔮 Next Steps

**To improve current score (0.78229):**
- [ ] **Advanced Feature Engineering**: 
  - Extract title from name (Mr, Mrs, Miss, etc.)
  - Create total family feature (`SibSp + Parch`)
  - Age binning into groups
- [ ] **More sophisticated models**: Random Forest, XGBoost, LightGBM
- [ ] **Ensemble Methods**: Voting, Stacking
- [ ] **Hyperparameter Tuning**: GridSearch/RandomSearch
- [ ] **Stratified Cross-Validation**: Better performance estimation
- [ ] **Feature Importance Analysis**: Identify most predictive variables

**Goal**: Achieve score >0.80 (Top 20%)

## 📚 References

- [Titanic Competition on Kaggle](https://www.kaggle.com/c/titanic)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Pandas Documentation](https://pandas.pydata.org/)

---

**⭐ If this project was helpful, consider giving it a star!**

**🤝 Contributions are welcome!** Feel free to open issues or pull requests.
