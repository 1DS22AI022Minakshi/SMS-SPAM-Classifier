# 📩 SMS Spam Classifier
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![NLP](https://img.shields.io/badge/NLP-Text%20Classification-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

SMS Spam Classifier is a **machine learning–based Natural Language Processing (NLP) project** that automatically classifies SMS messages as **Spam** or **Ham (Not Spam)** using text preprocessing and supervised learning algorithms.

---

## 📌 Project Overview

Spam messages pose security and usability challenges.  
This project applies **text preprocessing, feature extraction, and classification models** to detect spam messages with high accuracy.  
A **Streamlit web interface** allows real-time message classification.

---

## ✨ Features

- **Text Preprocessing**
  - Tokenization
  - Stop-word removal
  - Stemming / Lemmatization
- **Feature Extraction**
  - TF-IDF Vectorizer
  - Count Vectorizer
- **Machine Learning Models**
  - Naive Bayes
  - Logistic Regression
  - Random Forest
- **Real-Time Prediction**
  - Classifies SMS as Spam or Ham
- **Web Interface**
  - Interactive Streamlit application

---

## 📂 Dataset

- **SMS Spam Collection Dataset**
- Contains labeled SMS messages:
  - `spam`
  - `ham`

Preprocessing includes:
✔ Lowercasing  
✔ Removing punctuation  
✔ Removing stopwords  
✔ Vectorization  

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:** NumPy, Pandas, NLTK  
- **Machine Learning:** scikit-learn  
- **NLP:** TF-IDF, CountVectorizer  
- **Web App:** Streamlit  

---

## 🧠 Models Implemented

- Multinomial Naive Bayes
- Logistic Regression
- Random Forest Classifier

---

## 📊 Model Performance

| Model | Accuracy |
|------|----------|
| **Naive Bayes** | **~98%** |
| Logistic Regression | ~97% |
| Random Forest | ~96% |

✔ Naive Bayes performed best due to suitability for text classification.

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🗂️ Project Structure

sms-spam-classifier/
│
├── data/
│ └── spam.csv
├── notebooks/
│ └── sms_spam_classifier.ipynb
├── models/
│ └── model.pkl
├── app.py
├── requirements.txt
└── README.md


## Dataset
The project uses the **SMS Spam Collection Dataset**

## Installation
### Prerequisites
- Python 3.x
- Jupyter Notebook or any Python IDE
- Required libraries: 
  ```sh
  pip install numpy pandas scikit-learn nltk streamlit
  ```

## Usage
1. Clone the repository:
   ```sh
   git clone https://github.com/yourusername/sms-spam-classifier.git
   cd sms-spam-classifier
   ```
2. Run the Jupyter Notebook for model training:
   ```sh
   jupyter notebook sms_spam_classifier.ipynb
   ```
3. Train the model and evaluate performance.
4. Launch the Streamlit web app:
   ```sh
   streamlit run app.py
   ```
5. Enter SMS text and classify messages as spam or ham.



## Future Improvements
- Improve accuracy using Deep Learning models (LSTMs, Transformers).
- Deploy as an API for real-time spam detection.
- Enhance the web interface with a mobile-friendly design.




