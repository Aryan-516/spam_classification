# 📧 Spam SMS Classification

This project builds a machine learning model to classify SMS messages as either **Spam** or **Ham** using Python and common NLP techniques.

## Overview

The workflow includes:
- loading the SMS dataset
- cleaning and preprocessing text data
- transforming messages into numerical features
- training a classifier
- evaluating model performance
- making predictions on new messages

---

## 🚀 Features

- Text preprocessing and cleaning
- Feature extraction using TF-IDF
- Model training and evaluation
- Prediction workflow for new SMS messages

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| NLP | NLTK |
| Machine Learning | Scikit-learn |
| Development | Jupyter Notebook |

---

## 📂 Project Structure

```text
spam_classification_project/
├── data/
│   └── spam (1).csv
├── models/
├── notebooks/
│   └── sms_spam__classifier.ipynb
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   └── predict.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Dataset

- SMS Spam Collection Dataset
- Binary Classification
  - **Spam**
  - **Ham**

---

## ⚙️ Workflow

1. Load Dataset
2. Data Cleaning
3. Text Preprocessing
4. Feature Engineering
5. Train-Test Split
6. Model Training
7. Performance Evaluation
8. Prediction

---

## 📈 Results

| Metric | Value |
|---------|-------|
| Accuracy | **XX%** |
| Precision | XX |
| Recall | XX |
| F1 Score | XX |

---



### Word Cloud

*(Add screenshot here if available)*

---

## ▶️ Installation

1. Open the project folder.
2. Create and activate a virtual environment (recommended).
3. Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn nltk jupyter
```

4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook:

```text
notebooks/sms_spam__classifier.ipynb
```

---



## Future Improvements

- Add a web interface for prediction
- Compare multiple classifiers
- Improve preprocessing and feature engineering
- Deploy the model as an API