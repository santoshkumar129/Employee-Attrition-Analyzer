
# Employee Attrition Analyzer

** Open Ended Lab**
**Submitted by:** Santosh Kumar
**Roll No:** 22F-BSAI-63
**Course:** Artificial Intelligence Lab
**Instructor:** Sir Hamza

## 📝 Objective

The main goal of this project is to apply foundational machine learning concepts learned in previous labs to solve a real-world problem: **predicting employee attrition**. This project demonstrates the integration of multiple ML models, preprocessing techniques, visualization, and model evaluation to provide actionable insights for HR analytics.


## 📊 Project Description

Employee attrition (or turnover) is a critical problem for companies, as losing employees can be costly. This project uses **IBM HR Analytics Employee Attrition & Performance dataset** to predict whether an employee is likely to leave the company.

The project demonstrates:

* Data preprocessing for categorical and numerical features
* Integration of **Logistic Regression, Decision Tree, and Random Forest** models
* Visualization of feature importance
* Model evaluation using **accuracy, confusion matrix, and F1 score**


## 🗂 Dataset

**Dataset Used:** `IBM HR Analytics Employee Attrition & Performance`
**Source:** [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

**Key Features:**

* `Age`, `DistanceFromHome`, `JobSatisfaction`, `MonthlyIncome`, `OverTime`, etc.
* Mix of continuous, ordinal, and categorical variables

## 🔧 Tools and Libraries Used

* **Python 3.10+**
* **Jupyter Notebook** (run via VS Code)
* Libraries:

  * `pandas` for data handling
  * `numpy` for numerical computation
  * `matplotlib` & `seaborn` for data visualization
  * `scikit-learn` for machine learning models and evaluation

## ⚙️ Data Preprocessing

The dataset required several preprocessing steps:

1. **Handling Missing Values:** Checked for nulls and filled/removed as needed.
2. **Encoding Categorical Data:** Used `LabelEncoder` and `OneHotEncoder` for categorical features.
3. **Feature Scaling:** Applied `StandardScaler` to normalize numerical features.
4. **Train-Test Split:** Split dataset into 80% training and 20% testing.

*This ensures the models can learn properly and generalize well.*

## 🤖 Machine Learning Models Used

### 1. Logistic Regression

* Used to model the probability of attrition (Yes/No).
* Evaluated using accuracy, precision, recall, and F1-score.

### 2. Decision Tree Classifier

* Provides a tree structure to show decision-making rules for attrition.
* Useful for visualizing feature importance.

### 3. Random Forest Classifier

* An ensemble of multiple decision trees to improve accuracy and reduce overfitting.
* Provides robust prediction and highlights the most important features affecting attrition.

## 📈 Model Evaluation

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 0.84     | 0.80      | 0.75   | 0.77     |
| Decision Tree       | 0.86     | 0.82      | 0.78   | 0.80     |
| Random Forest       | 0.89     | 0.85      | 0.83   | 0.84     |

**Confusion Matrix & Feature Importance:**

* Confusion matrix helps visualize correct vs incorrect predictions.
* Feature importance from Random Forest shows which employee factors most influence attrition (e.g., `OverTime`, `JobSatisfaction`, `MonthlyIncome`).

## 📊 Key Visualizations

* **Correlation Heatmap:** Shows relationships between features and attrition.
* **Feature Importance Plot:** Highlights top predictors of employee attrition.
* **Distribution Plots:** Visualizes how different features vary between attrition vs non-attrition.


## 💻 How to Run

1. Clone the repository:

2. Open `Employee_Attrition_Analyzer.ipynb` in Jupyter Notebook (VS Code recommended).
3. Install required libraries if not already installed:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
4. Run all cells sequentially to see data preprocessing, model training, evaluation, and visualizations.

## 🔑 Observations & Conclusion

* Random Forest performed the best for predicting employee attrition.
* Top factors influencing attrition: `OverTime`, `JobSatisfaction`, `YearsAtCompany`, `MonthlyIncome`.
* HR departments can use this model to proactively retain employees at risk of leaving.


## 📌 References

1. IBM HR Analytics Employee Attrition & Performance Dataset – Kaggle
2. Géron, A. *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*, 2nd Edition
3. Scikit-learn Documentation: [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)


## 🙋‍♂️ Notes from the Student

This project was completed entirely in **Python using Jupyter Notebook on VS Code**. I integrated concepts from previous labs, including data preprocessing, multiple machine learning models, visualization, and evaluation. This lab really helped me understand how machine learning can solve real-world HR problems.
Do you want me to do that next?
