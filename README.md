# Spam-Detection-NLP
Spam detection using NLP and Machine Learning
# 📧 Spam Detection Using NLP and Machine Learning

## 📌 Project Overview

This project focuses on detecting spam messages using Natural Language Processing (NLP) and Machine Learning techniques.

The goal is to classify text messages into two categories:

- **Spam:** Unwanted or potentially fraudulent messages.
- **Ham:** Legitimate and normal messages.

The project explores different text preprocessing techniques, feature extraction methods, and machine learning algorithms to compare their performance in spam classification.

## 🎯 Project Objectives

- Clean and preprocess text data.
- Convert text into numerical features.
- Train multiple machine learning classifiers.
- Evaluate model performance.
- Compare different classification algorithms.
- Explore Persian and English text preprocessing techniques.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- NLTK
- NumPy
- Joblib
- Jupyter Notebook

## 📊 Dataset

The project uses a spam message dataset containing two categories:

- **Ham:** Normal messages
- **Spam:** Unwanted messages

The dataset is loaded from `spam.csv`.

The main columns are:

- `v1`: Message label (spam or ham)
- `v2`: Message content

## 🧹 Data Preprocessing

Several text preprocessing techniques are explored:

1. Removing punctuation
2. Removing numbers
3. Removing extra spaces
4. Removing single-character words
5. Removing stopwords
6. Normalizing Persian characters
7. Preparing text for machine learning

These techniques help transform raw text into a format suitable for classification.

## 🔢 Feature Extraction

Two feature extraction techniques are explored:

### 1. CountVectorizer

Converts text documents into numerical vectors based on word frequencies.

### 2. TF-IDF Vectorizer

Converts text into numerical features by considering word frequency and importance across documents.

## 🤖 Machine Learning Models

The project experiments with five machine learning algorithms:

### 1. K-Nearest Neighbors (KNN)
A classification algorithm that predicts labels based on neighboring training examples.

### 2. Decision Tree
A tree-based algorithm that makes predictions using decision rules.

### 3. Random Forest
An ensemble learning algorithm that combines multiple decision trees.

### 4. AdaBoost
A boosting algorithm that combines weak learners to improve classification.

### 5. Logistic Regression
A supervised learning algorithm commonly used for text classification.

## 📈 Model Evaluation

The models are evaluated using classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report

These metrics help assess how effectively the models distinguish spam from legitimate messages.

Actual model scores are not included in this README because verified evaluation results have not yet been provided.

## 📁 Project Structure

```text
Spam-Detection-NLP/
│
├── 01_spam_classification_models.ipynb
├── 02_text_preprocessing_logistic_regression.ipynb
├── spam.csv
├── README.md
└── .gitignore
```

## 🚀 How to Run
