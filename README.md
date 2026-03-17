# 🚀 Startup Profit Prediction using Multiple Linear Regression

## 📌 Overview

This project builds a **Multiple Linear Regression model** to predict the **profit of startups** based on their spending in different departments:

* R&D Spend
* Administration
* Marketing Spend
* State (categorical variable)

The goal is to understand **which factors most influence profitability** and support **data-driven investment decisions**.

---

## 🎯 Objective

* Predict startup profit using historical data
* Analyze the impact of different spending categories
* Provide insights useful for **venture capital decision-making**

---

## 📊 Dataset

The dataset contains:

* **50 startup records**
* Features:

  * R&D Spend
  * Administration
  * Marketing Spend
  * State
* Target:

  * Profit

---

## ⚙️ Project Workflow

### 1. Data Exploration (EDA)

* Checked dataset structure and summary statistics
* Visualized relationships using:

  * Correlation heatmap
  * Pairplot
  * Profit distribution

### 2. Data Preprocessing

* Converted categorical variable (`State`) using **One-Hot Encoding**
* Avoided dummy variable trap using `drop_first=True`

### 3. Model Training

* Split data into **training and testing sets**
* Trained a **Linear Regression model**

### 4. Model Evaluation

The model was evaluated using:

* **R² Score**
* **Mean Absolute Error (MAE)**
* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**

---

## 📈 Results

* **R² Score:** 0.8987
* The model explains approximately **89.87% of the variance** in startup profit.

### 🔍 Key Insights

* **R&D Spend** has the strongest impact on profit
* **Marketing Spend** shows moderate influence
* **Administration** has relatively low impact

👉 This suggests that **investment in innovation (R&D)** is a key driver of startup success.

---

## 📉 Visualizations

* Actual vs Predicted Profit
* Residual Plot
* Feature Importance (Bar Chart)

These visualizations help validate model performance and interpret results.

---

## 🧠 Feature Importance

Feature importance was analyzed using model coefficients:

* Higher absolute coefficient → greater influence on profit

This improves **model interpretability**, which is critical in real-world AI applications.

---

## ▶️ How to Run the Project

### 1. Clone Repository

```bash
git clone https://github.com/Talha-742/startup-profitability-prediction
```

### 2. Install Dependencies

```bash
uv add pandas numpy matplotlib seaborn scikit-learn
```

### 3. Run Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells step-by-step.

---

## 📁 Project Structure

```
project/
│
├── dataset/
│   └── 50_startups_dataset.csv
│
├── MLR_project.ipynb
├── README.md
```

---

## 🚀 Key Takeaways

* Built a complete **ML regression pipeline**
* Applied **data preprocessing and encoding**
* Evaluated model using multiple metrics
* Interpreted results for **business decision-making**

---

## 🔮 Future Improvements

* Apply cross-validation
* Try advanced models (Random Forest, XGBoost)
* Deploy model as a web application

---

## 👨‍💻 Author

Talha
