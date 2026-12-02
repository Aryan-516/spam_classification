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
- Model training and evaluation across 11 different algorithms
- Ensemble modeling (Voting + Stacking Classifiers) for the final production model
- Prediction workflow for new SMS messages
---
 
## 🛠️ Tech Stack
 
| Category | Technologies |
|----------|--------------|
| Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| NLP | NLTK |
| Machine Learning | Scikit-learn, XGBoost |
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
 
- **Source:** SMS Spam Collection Dataset
- **Total messages:** 5,169 (after cleaning/deduplication)
- **Train / Test split:** 4,135 / 1,034 messages
- **Classification type:** Binary (Spam vs Ham)
- **Class distribution:**
| Class | Percentage |
|-------|-----------|
| Ham   | 87.37% |
| Spam  | 12.63% |
 
> The dataset is imbalanced (~7:1 ham-to-spam ratio), which is why **precision** and **recall** are reported alongside accuracy rather than relying on accuracy alone.
 
### Class Distribution
 
*(Insert the ham/spam pie chart image here)*
 
---
 
## ⚙️ Workflow
 
1. Load Dataset
2. Data Cleaning
3. Text Preprocessing
4. Feature Engineering (TF-IDF, max_features = 3000)
5. Train-Test Split
6. Model Training (11 algorithms)
7. Performance Evaluation
8. Ensemble Modeling (Voting / Stacking Classifier)
9. Prediction
---
 
## 📈 Results
 
### Individual Model Comparison
 
| Algorithm | Accuracy | Precision | Recall | F1 Score |
|-----------|----------|-----------|--------|----------|
| ETC (Extra Trees) | 0.9865 | 0.9835 | 0.9084 | 0.9444 |
| SVC | 0.9845 | 0.9675 | 0.9084 | 0.9370 |
| RF (Random Forest) | 0.9826 | 1.0000 | 0.8626 | 0.9262 |
| NB (Naive Bayes) | 0.9787 | 1.0000 | 0.8321 | 0.9083 |
| XGBoost | 0.9700 | 0.9237 | 0.8321 | 0.8755 |
| BgC (Bagging Classifier) | 0.9681 | 0.8889 | 0.8550 | 0.8716 |
| LR (Logistic Regression) | 0.9662 | 0.9286 | 0.7939 | 0.8560 |
| GBDT (Gradient Boosting) | 0.9565 | 0.9574 | 0.6870 | 0.8000 |
| DT (Decision Tree) | 0.9371 | 0.8438 | 0.6183 | 0.7137 |
| AdaBoost | 0.9197 | 0.7727 | 0.5191 | 0.6210 |
| KN (K-Neighbors) | 0.9197 | 1.0000 | 0.3664 | 0.5363 |
 
**Best individual model:** ETC (Extra Trees Classifier) — highest accuracy (98.65%) and F1 score (0.944) among single algorithms.
 
### Final Ensemble Models
 
Top-performing algorithms (SVC, Naive Bayes, ETC, etc.) were combined into ensemble models for the final production pipeline:
 
| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| Voting Classifier | 0.9913 | 0.9919 | 0.9389 | 0.9647 |
| **Stacking Classifier (final model)** | **0.9923** | **0.9920** | — | — |
 
**Confusion Matrix (Voting Classifier):**
```
[[902   1]
 [  8 123]]
```
- 902 Ham correctly classified, 1 Ham misclassified as Spam
- 123 Spam correctly classified, 8 Spam misclassified as Ham
The **Stacking Classifier** was selected as the final model, achieving the highest accuracy (99.23%) and precision (99.2%) of all approaches tested.
 
### Word Cloud
 
*(Add screenshot here if available)*
 
---
 
## ▶️ Installation
 
1. Open the project folder.
2. Create and activate a virtual environment (recommended).
3. Install the dependencies:
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn nltk jupyter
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
- Compare multiple classifiers *(done — see Results above)*
- Improve preprocessing and feature engineering
- Deploy the model as an API
 
