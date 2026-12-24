# 📈 ML Pipeline for Social Media Engagement Prediction

A machine learning project that classifies social media posts as high or low engagement. It explores a dataset of 12,000 posts, compares three classification models and reports their performance.

The results describe the dataset experiment; they are not a guarantee of future post performance. To reproduce it, open the [Jupyter notebook](NOTEBOOK/SocialMediaEngagementPrediction.ipynb).

---

## 🚀 Project Overview

Social media platforms generate massive amounts of user interaction data every day. Understanding and predicting engagement can help businesses optimize campaigns, improve audience reach, and increase content effectiveness.

This project builds an end-to-end machine learning pipeline to classify whether a social media post will achieve **high engagement** or **low engagement** based on content, sentiment, platform information, and user behavior metrics.

---

## 🎯 Objective

The objective of this project is to:

- Perform exploratory data analysis (EDA)
- Handle missing values and preprocess data
- Engineer useful features
- Train multiple machine learning models
- Compare model performance
- Identify the best performing algorithm for engagement prediction

---

## 📊 Dataset Information

| Attribute | Value |
|----------|-------|
| Dataset Size | 12,000 social media posts |
| Features | 28 original features |
| Target Variable | `engagement_class` |
| Missing Values | Present only in `mentions` column |
| Data Types | Numerical, Categorical, Datetime |

### Features Included

- Platform information
- Post content
- Sentiment score
- Toxicity score
- Hashtags and mentions
- Likes, shares, comments
- User engagement history
- Campaign details
- Buzz metrics

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Missing value handling
- Datetime feature removal
- Label encoding of categorical variables
- Feature scaling using StandardScaler
- Train-test split using stratified sampling

---

## 🏗 Feature Engineering

A binary target variable called `engagement_class` was created:

- `1` → High engagement
- `0` → Low engagement

The median engagement rate was used as the threshold for classification.

---

## 🤖 Machine Learning Models

Three machine learning algorithms were implemented and evaluated:

### 1️⃣ Logistic Regression
A linear classification model used as a baseline.

### 2️⃣ Decision Tree Classifier
A non-linear model capable of learning complex feature interactions.

### 3️⃣ Random Forest Classifier
An ensemble learning technique combining multiple decision trees.

---

## 📈 Model Performance

| Model | Accuracy |
|-------|----------|
| Logistic Regression | **50.58%** |
| Decision Tree | **94.29%** |
| Random Forest | **95.92%** |

🏆 **Best Performing Model:** Random Forest Classifier

---

## 📉 Accuracy Comparison

The figure below compares the performance of all three models.

![Model Comparison](images/model_comparison.png)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook
- Git
- GitHub

---

## 📂 Project Structure

```text
ML-pipeline-for-Social-Media-Engagement-Prediction/
│
├── DATA/
│   └── Social Media Engagement Dataset.xlsx
│
├── NOTEBOOK/
│   └── SocialMediaEngagementPrediction.ipynb
│
├── images/
│
├── README.md
│
└── .gitignore
```

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/nagasaipradhyumnapoola/ML-pipeline-for-Social-Media-Engagement-Prediction.git
```

Move into the project directory:

```bash
cd ML-pipeline-for-Social-Media-Engagement-Prediction
```

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
NOTEBOOK/SocialMediaEngagementPrediction.ipynb
```

---

## 🔍 Key Findings

- Traditional linear models struggled with the complex relationships in engagement data.
- Tree-based models significantly outperformed linear models.
- Random Forest achieved the highest accuracy due to its ability to capture non-linear interactions and reduce overfitting.

---

## 📌 Future Improvements

- Hyperparameter tuning using GridSearchCV
- XGBoost and LightGBM implementation
- Feature importance analysis
- Model deployment using Flask or FastAPI
- Real-time engagement prediction dashboard

---

## 👨‍💻 Author

**Nagasai Pradhyumna Poola**

- SRM Institute of Science and Technology
- Computer Science Engineering
- Interested in Machine Learning, Quantitative Finance, and AI

GitHub:
https://github.com/nagasaipradhyumnapoola

LinkedIn:
https://linkedin.com/in/naga-sai-pradhyumna-poola-2b6a47368

---

## ⭐ If you found this project useful, consider giving it a star.
