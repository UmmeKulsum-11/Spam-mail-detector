# 📩 Spam Mail Detector

## 📌 Project Overview
Spam Mail Detector is a Machine Learning project that classifies SMS messages into two categories: Spam and Ham (Legitimate).

It uses Natural Language Processing (NLP), TF-IDF feature extraction, and the Multinomial Naive Bayes algorithm.

## 🎯 Objective
To build a machine learning classifier that identifies unwanted spam messages using textual data.

## 📂 Dataset
**UCI SMS Spam Collection Dataset**

- Total messages: 5,572
- Ham messages: 4,825
- Spam messages: 747

## 🛠️ Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn

## ⚙️ Project Workflow
1. Dataset Loading
2. Text Preprocessing
3. Lowercasing and Special Character Removal
4. Tokenization
5. Stopword Removal
6. TF-IDF Feature Extraction
7. Train-Test Split (80:20)
8. Multinomial Naive Bayes Model Training
9. Model Evaluation
10. Custom Message Prediction

## 🤖 Machine Learning Algorithm
**Multinomial Naive Bayes**

## 📊 Model Performance

- Accuracy: 96.50%
- Spam Precision: 1.00
- Spam Recall: 0.74
- Spam F1-score: 0.85
- Ham F1-score: 0.98

## 📈 Confusion Matrix Results

- True Ham: 966
- False Spam: 0
- Missed Spam: 39
- True Spam: 110

## 🧪 Sample Predictions

| Message | Prediction |
|---|---|
| You have won a free iPhone! Claim now! | Spam |
| Hello, how are you? Let's meet tomorrow? | Ham |

## ▶️ How to Run
1. Download the notebook.
2. Open it in Google Colab.
3. Upload the SMS Spam Collection dataset.
4. Run all notebook cells sequentially.

## 🎓 Skills Gained
- Text Preprocessing
- Natural Language Processing
- Feature Extraction
- Machine Learning Classification
- Model Evaluation

## 👩‍💻 Author
Umme Kulsum

**QSkill AI/ML Internship – Project 2**
