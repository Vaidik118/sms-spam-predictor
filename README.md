# 📩 SMS Spam Predictor

A Machine Learning project that classifies SMS messages as **Spam** or **Not Spam** using Natural Language Processing (NLP) and Multinomial Naive Bayes.

Built with Python, Scikit-learn, and Streamlit, this project provides an interactive web application to detect unwanted messages.

## 🚀 Features

- Classifies messages as Spam or Not Spam.
- Text preprocessing using NLTK.
- TF-IDF text vectorization.
- Multinomial Naive Bayes classification.
- Interactive Streamlit web interface.
- Pre-trained model for instant predictions.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Streamlit

## 🧠 Machine Learning Approach

The project follows these steps:

1. Load and explore the SMS dataset.
2. Clean and preprocess text messages.
3. Remove punctuation and stopwords.
4. Apply stemming using Porter Stemmer.
5. Convert text into numerical features using TF-IDF.
6. Train and evaluate multiple classification algorithms.
7. Use Multinomial Naive Bayes for final predictions.

**Reported Model Accuracy:** 98.07%

## 📂 Project Structure

```text
sms-spam-predictor/
│
├── app.py
├── sms-spam-predictor.ipynb
├── spam.csv
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Vaidik118/sms-spam-predictor.git
cd sms-spam-predictor
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Linux / macOS**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to use the application.

## 🔍 How It Works

1. Enter an SMS message in the application.
2. The message is cleaned and preprocessed.
3. TF-IDF converts the processed text into numerical features.
4. The trained Multinomial Naive Bayes model predicts the result.
5. The application displays **Spam** or **Not Spam**.

## 📚 Key Learnings

- Text preprocessing and Natural Language Processing.
- TF-IDF feature extraction.
- Naive Bayes classification.
- Model training and evaluation.
- Deploying a Machine Learning model using Streamlit.

## 👨‍💻 Author

**Vaidik Vala**

- GitHub: https://github.com/Vaidik118
- LinkedIn: https://www.linkedin.com/in/vaidik-vala-v118/
- Portfolio: https://vaidikvala.netlify.app/
