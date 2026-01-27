# 📰 News Article Classification using NLP

## 📌 Project Overview
The objective of this project is to build a machine learning model that automatically classifies news articles into predefined categories using Natural Language Processing (NLP) techniques.

## 📊 Dataset Information
- **Source**: News Article Classification Dataset
- **Total Records**: 50,000
- **Columns**:
  - category (target)
  - headline
  - short_description
  - keywords
  - links (dropped during preprocessing)

## 🔍 Data Preprocessing
- Removed unnecessary column (`links`)
- Converted all text to lowercase
- Replaced hyphens in keywords with spaces
- Removed punctuation and special characters
- Removed stopwords
- Combined headline, short description, and keywords into a single text column
- Applied:
  - Tokenization
  - Stemming
  - Lemmatization

## 🧠 Feature Engineering
- Bag of Words (BoW)
- TF-IDF Vectorization
- Word Embeddings using **Word2Vec**

## 🤖 Models Implemented
- Support Vector Machine (SVM)
- Logistic Regression
- Naive Bayes
- Random Forest

## 📈 Model Performance
| Model               | Accuracy |
|---------------------|----------|
| SVM                 | 78.12%   |
| Logistic Regression | 76.05%   |
| Naive Bayes         | 76.45%   |
| Random Forest       | 67.37%   |

**Best Performing Categories**:
- Style & Beauty
- Sports
- Food & Drink

## 🏆 Conclusion
- SVM achieved the highest accuracy among all models
- TF-IDF proved effective for text representation
- Word embeddings captured semantic relationships between words

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- NLTK
- Scikit-learn
- Gensim
- Matplotlib, Seaborn

