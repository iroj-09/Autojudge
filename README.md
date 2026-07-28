# 🚀 AutoJudge: Predicting Programming Problem Difficulty

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn">
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-red?logo=streamlit">
  <img src="https://img.shields.io/badge/Status-Completed-success">
</p>

---

## 📌 Overview

**AutoJudge** is a Machine Learning-powered web application that automatically predicts the **difficulty of competitive programming problems** using only their textual descriptions.

Online coding platforms such as **Codeforces**, **CodeChef**, **Kattis**, and **LeetCode** assign each programming problem a difficulty category and a numerical rating. These ratings are generally based on expert judgement and community feedback.

AutoJudge automates this process by analyzing the textual content of programming problems and predicting both:

- 🎯 **Problem Difficulty Class** (Easy / Medium / Hard)
- 📈 **Problem Difficulty Score** (Numerical Rating)

The project uses Natural Language Processing (NLP), handcrafted textual features, and Machine Learning models to provide fast and reliable predictions through a simple Streamlit interface.

---

# 🎯 Problem Statement

The objective of this project is to build an intelligent system capable of predicting the difficulty of programming problems using only textual information.

The system predicts:

### ✅ Classification Task

Predict the problem class:

- Easy
- Medium
- Hard

### ✅ Regression Task

Predict the numerical difficulty score of the problem.

The prediction relies only on:

- Problem Description
- Input Description
- Output Description

---

# ✨ Features

- Predicts programming problem difficulty class
- Predicts numerical difficulty score
- Uses only textual descriptions
- Automatic feature engineering
- Interactive Streamlit web interface
- Real-time predictions
- Lightweight and fast inference

---

# 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Machine Learning | Scikit-Learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Web Framework | Streamlit |
| Development | Jupyter Notebook |

---

# 📂 Project Structure

```text
AutoJudge/
│
├── app.py                         # Streamlit application
├── AutoJudge.ipynb                # Model training notebook
├── requirements.txt
│
├── problems_data.jsonl            # Dataset
│
├── difficulty_classifier.pkl      # Trained classification model
├── difficulty_regressor.pkl       # Trained regression model
│
└── README.md
```

---

# 📊 Dataset

Each programming problem contains:

- Title
- Problem Description
- Input Description
- Output Description
- Problem Class (Easy / Medium / Hard)
- Problem Score (Numerical)

The dataset already contains labeled programming problems, eliminating the need for manual data collection or annotation.

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Cleaned text data
- Combined description, input, and output fields
- Handled missing values
- Generated handcrafted textual features

Combined text format:

```
Description + Input Description + Output Description
```

---

# 🔍 Feature Engineering

The project extracts meaningful textual features, including:

- Combined problem text
- Text length
- Number of digits
- Number of mathematical symbols
- Graph keyword detection
- Tree keyword detection
- Dynamic Programming (DP) keyword detection
- Recursion keyword detection
- TF-IDF vectorization

These features capture both the semantic meaning and structural complexity of programming problems.

---

# 🤖 Machine Learning Models

## Model 1 — Classification

Predicts:

- Easy
- Medium
- Hard

Algorithms explored:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

Saved Model:

```
difficulty_classifier.pkl
```

---

## Model 2 — Regression

Predicts the numerical difficulty score.

Algorithms explored:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

Saved Model:

```
difficulty_regressor.pkl
```

---

# 📈 Model Evaluation

### Classification

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Regression

Evaluation Metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

# 🌐 Web Application

The Streamlit application allows users to:

1. Enter the **Problem Description**
2. Enter the **Input Description**
3. Enter the **Output Description**
4. Click **Predict Difficulty**

The application displays:

- ✅ Predicted Difficulty Class
- 📈 Predicted Difficulty Score

---

# 🚀 Installation

## Clone the repository

```bash
git clone https://github.com/iroj-09/AutoJudge.git
```

## Move into the project directory

```bash
cd AutoJudge
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Launch the application

```bash
streamlit run app.py
```

---

# 📷 Workflow

```text
               Programming Problem
                      │
                      ▼
             Text Preprocessing
                      │
                      ▼
            Feature Engineering
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
 Classification Model       Regression Model
        ▼                           ▼
Difficulty Class        Numerical Difficulty Score
        └─────────────┬─────────────┘
                      ▼
             Streamlit Web Interface
```

---

# 🎯 Project Objectives Achieved

- ✅ Data preprocessing
- ✅ Text feature engineering
- ✅ Feature vectorization
- ✅ Difficulty classification
- ✅ Difficulty score prediction
- ✅ Model evaluation
- ✅ Interactive web application

---

# 🔮 Future Improvements

- Transformer-based models (BERT / CodeBERT)
- Sentence Transformer embeddings
- Explainable AI (SHAP)
- FastAPI REST API
- Docker support
- Cloud deployment
- Confidence score prediction
- Multi-language support

---


# 👨‍💻 Author

**Praveen Roj**

- GitHub: https://github.com/iroj-09

---

## ⭐ Support

If you found this project useful:

⭐ Star the repository

---

> **AutoJudge** leverages Natural Language Processing and Machine Learning to automate programming problem difficulty assessment, enabling consistent and scalable evaluation of competitive programming problems.
