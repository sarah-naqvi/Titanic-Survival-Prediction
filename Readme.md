# 🚢 Titanic Survival Prediction

## 📌 Overview

This project focuses on analyzing the Titanic dataset and building a machine learning model to predict whether a passenger survived or not. It follows the complete data science workflow — from data cleaning to model evaluation.

---

## 🎯 Objective

The goal of this project is to:

* Understand real-world data analysis
* Perform data cleaning and preprocessing
* Visualize patterns and insights
* Build a machine learning model for prediction

---

## 📂 Dataset

The dataset used is the **Titanic dataset**, which includes passenger details such as:

* Age
* Sex
* Passenger Class (Pclass)
* Fare
* Family information

**Target Variable:**

* `Survived` (0 = No, 1 = Yes)

---

## 🛠️ Tech Stack

* **Python**
* **Pandas & NumPy** – data handling
* **Matplotlib & Seaborn** – data visualization
* **Scikit-learn** – machine learning
* **Google Colab**

---

## 🔍 Workflow

### 1. Data Cleaning

* Handled missing values (e.g., Age)
* Removed irrelevant columns
* Converted categorical data into numerical format

### 2. Data Visualization

* Bar plots → survival comparison
* Histograms → distribution analysis
* Heatmaps → correlation analysis

### 3. Feature Engineering

* Created a new feature: `FamilySize = SibSp + Parch`

### 4. Model Building

* Used **Logistic Regression** for classification

### 5. Model Evaluation

* Accuracy Score
* Confusion Matrix

---

## 📊 Results

* Achieved accuracy of **~75%–85%**
* Model performs well for basic classification
* Some misclassifications observed (expected in real data)

---

## 📈 Key Insights

* Females had higher survival rates
* First-class passengers were more likely to survive
* Family size had an impact on survival

---

## 📁 Project Structure

```
├── Titanic-Dataset.csv
├── titanic_analysis.ipynb
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/sarah-naqvi/titanic-survival-prediction.git
```

2. Open the notebook

```bash
cd titanic-survival-prediction
jupyter notebook
```

3. Run all cells step by step

---

## 📸 Outputs

* Data visualizations (plots & graphs)
* Confusion matrix
* Accuracy score

---

## 📚 What I Learned

* Importance of data cleaning
* Role of visualization in analysis
* Basics of machine learning models
* End-to-end data science workflow

---

## 🤝 Contributing

Feel free to fork this repo and improve the project!

---

## ⭐ Acknowledgements

* Titanic Dataset (Kaggle)
* Scikit-learn Documentation

---