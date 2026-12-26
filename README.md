# Fraud-Detection

# Fraud Detection Project

---

## Overview

This project focuses on detecting **fraudulent transactions** in financial data using **machine learning**. The dataset contains **6,362,620 transactions**, of which **8,213 are fraudulent (0.13%)**, with diverse features that help identify potentially fraudulent activities.

The main goal is to build a predictive model that can classify transactions as **fraudulent** or **legitimate**.

---

## Dataset

The dataset used in this project was sourced from Kaggle:

🔗 [Fraud Detection Dataset on Kaggle](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download)

---

## Model

The model is **Logistic Regression** with `class_weight='balanced'`, using **StandardScaler** for numeric features and **one-hot encoding** of the transaction type.

---

## Results

- Dataset: **6,362,620 transactions**, of which **8,213 are fraudulent (0.13%)**
- Test set: **1,908,786 transactions**, including **2,464 fraudulent** transactions
- The model caught **94% of fraud (recall 0.94)** at **precision 0.02**
- Tuned decision threshold: **0.367**, saved in `best_threshold.json`

With fraud making up only 0.13% of transactions, accuracy is not a meaningful headline metric: a model that never flags fraud would already appear highly accurate while catching nothing. The chosen operating point therefore favours catching fraud over avoiding false alarms, which is why recall is high while precision is low.

---

## Key Features

- **Data Preprocessing**: Handling missing values, encoding categorical variables, and feature scaling.
- **Exploratory Data Analysis (EDA)**: Understanding patterns and distributions in the data.
- **Model Training**: Logistic Regression with `class_weight='balanced'`, StandardScaler, and one-hot transaction type.
- **Evaluation Metrics**: Precision, recall, and F1-score — appropriate metrics for this highly imbalanced problem.

---

## Tools and Libraries

- **Python**: Programming language.
- **Pandas**: Data manipulation and analysis.
- **NumPy**: Numerical computations.
- **Scikit-learn**: Machine learning models and evaluation.
- **Matplotlib & Seaborn**: Data visualisation.

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/Puyangolestani/Fraud-Detection.git
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter Notebook or Python script to explore the project.

---

## Future Work

- Experiment with advanced models like **XGBoost** or **Neural Networks**.
- Implement **real-time fraud detection** using streaming data.
- Improve feature engineering to capture more complex patterns.

---

## Acknowledgements

- Dataset provided by [Kaggle](https://www.kaggle.com/).
- Inspired by real-world fraud detection challenges.

---

## Contact

For questions or feedback, feel free to reach out:

- **Email**: Puyan.Golestani@gmail.com
- **LinkedIn**: [Puyan Golestani](https://www.linkedin.com/in/puyan-golestani/)
- **GitHub**: [Puyangolestani](https://github.com/Puyangolestani)
