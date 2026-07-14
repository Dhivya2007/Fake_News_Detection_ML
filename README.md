# 📰 Fake News Detection Using Machine Learning

## 📌 Project Overview

The Fake News Detection System is a Machine Learning-based application that classifies news articles as **Real** or **Fake** using Natural Language Processing (NLP) techniques. The project preprocesses textual data, extracts features using TF-IDF Vectorization, trains multiple machine learning models, and deploys the best-performing model using a Streamlit web application.

---

## 🎯 Objectives

- Detect fake news automatically using Machine Learning.
- Compare the performance of multiple classification algorithms.
- Deploy the trained model with an interactive Streamlit user interface.
- Help reduce the spread of misinformation.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Pickle

---

## 📂 Dataset

The dataset consists of news articles with the following features:

| Feature | Description |
|---------|-------------|
| text | News article content |
| label | 0 = Fake News, 1 = Real News |

### Dataset Preprocessing
- Removed missing values
- Removed duplicate records
- Converted text to lowercase
- Removed special characters
- Applied TF-IDF Vectorization

---

## 🤖 Machine Learning Models Used

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Naive Bayes
- Ensemble Model (Voting Classifier)

---

## 📊 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | ~82% |
| Random Forest | ~84% |
| SVM | ~85% |
| Naive Bayes | ~86% |
| Ensemble Model | ~85% |

**Best Performing Model:** Naive Bayes

---

## ⚙️ Project Workflow

1. Load Dataset
2. Data Cleaning
3. Text Preprocessing
4. TF-IDF Feature Extraction
5. Train-Test Split
6. Train Machine Learning Models
7. Evaluate Model Performance
8. Save Best Model using Pickle
9. Deploy using Streamlit
10. Predict Real/Fake News

---

## 📁 Project Structure

```
FakeNewsProject/
│── app.py
│── model.pkl
│── vectorizer.pkl
│── fake_new_dataset.xlsx
│── README.md
```

---

## 🚀 How to Run the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/FakeNewsProject.git
```

### Install Required Packages

```bash
pip install streamlit pandas scikit-learn openpyxl matplotlib seaborn
```

### Run the Application

```bash
streamlit run app.py
```

---

## 💻 Application Features

- User-friendly Streamlit interface
- Manual news article input
- Dataset news selection using dropdown
- Real-time Fake/Real prediction
- Fast and lightweight prediction

---

## 📸 Output

The application predicts whether the entered news article is:

🟢 **Real News**

or

🔴 **Fake News**

---

## 🔮 Future Enhancements

- Deep Learning (LSTM/BERT)
- Live News API Integration
- Multilingual Fake News Detection
- Sentiment Analysis
- Confidence Score for Predictions

---

## 👩‍💻 Author

**Dhivya K**

B.E. Computer Science and Engineering

Kongu Engineering College

---

## 📄 License

This project is developed for educational and academic purposes.
