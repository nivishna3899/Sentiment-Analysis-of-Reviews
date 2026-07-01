# 📊 Sentiment Analysis of Customer Reviews using Machine Learning

## 📌 Project Overview

This project is a **Machine Learning-based Sentiment Analysis System** that classifies customer reviews as **Positive** or **Negative**. It performs data preprocessing, feature extraction using **TF-IDF**, trains multiple machine learning models, compares their performance, and predicts the sentiment of new reviews.

The project is implemented in **Python** using **Google Colab** and popular machine learning libraries such as **Scikit-learn**, **NLTK**, **Pandas**, and **Matplotlib**.

---

## 🚀 Features

* Upload customer review dataset (`reviews.csv`)
* Data cleaning and preprocessing
* Remove punctuation, URLs, numbers, and stopwords
* Perform word stemming using Porter Stemmer
* Visualize sentiment distribution
* Visualize review length distribution
* Convert text into numerical features using TF-IDF
* Train multiple Machine Learning models

  * Multinomial Naive Bayes
  * Logistic Regression
* Compare model performance
* Generate Classification Report
* Display Confusion Matrix
* Save trained model and vectorizer
* Predict sentiment for custom reviews
* Batch prediction using CSV files

---

## 📂 Project Structure

```
Sentiment-Analysis/
│
├── reviews.csv                 # Dataset
├── Part1_Preprocessing.ipynb   # Data preprocessing & visualization
├── Part2_ModelTraining.ipynb   # Feature extraction & model training
├── Part3_Prediction.ipynb      # Predict new reviews
│
├── sentiment_model.pkl         # Saved trained model
├── vectorizer.pkl              # Saved TF-IDF vectorizer
│
├── Predicted_Reviews.csv       # Prediction output
│
├── requirements.txt
└── README.md
```

---

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK
* Scikit-learn
* Joblib

---

## 📊 Machine Learning Pipeline

### Step 1: Data Collection

Customer reviews are loaded from a CSV file containing:

| Column    | Description          |
| --------- | -------------------- |
| review    | Customer review text |
| sentiment | Positive or Negative |

---

### Step 2: Data Preprocessing

The following preprocessing techniques are applied:

* Convert text to lowercase
* Remove URLs
* Remove punctuation
* Remove numbers
* Remove stopwords
* Perform stemming
* Generate cleaned review text

---

### Step 3: Feature Extraction

TF-IDF Vectorization is used to convert text into numerical features.

```
Text
      ↓
Cleaning
      ↓
TF-IDF
      ↓
Machine Learning Model
```

---

### Step 4: Model Training

The project trains two machine learning models:

* Multinomial Naive Bayes
* Logistic Regression

The dataset is split into:

* Training: 80%
* Testing: 20%

---

### Step 5: Model Evaluation

The following evaluation metrics are used:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

The best-performing model is automatically selected.

---

### Step 6: Model Saving

The trained model is saved as:

```
sentiment_model.pkl
```

The TF-IDF vectorizer is saved as:

```
vectorizer.pkl
```

---

### Step 7: Prediction

Users can enter any review, and the model predicts:

* Positive 😊
* Negative 😞

Confidence scores are also displayed.

Example:

```
Input:
This product is amazing and works perfectly.

Prediction:
Positive 😊

Confidence:
98.45%
```

---

## 📈 Visualizations

The project generates:

* Sentiment Distribution
* Review Length Distribution
* Model Accuracy Comparison
* Confusion Matrix

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Sentiment-Analysis.git
```

### 2. Navigate to the Project

```bash
cd Sentiment-Analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Google Colab or Jupyter Notebook

Run the notebooks in the following order:

1. Part 1 – Data Preprocessing
2. Part 2 – Model Training
3. Part 3 – Prediction

---

## 📦 Required Libraries

```
pandas
numpy
matplotlib
seaborn
nltk
scikit-learn
joblib
```

---

## 📷 Sample Output

```
Enter a Review:

I really enjoyed this product.

Predicted Sentiment:
Positive 😊

Confidence:
97.63%
```

---

## 📚 Future Improvements

* Multi-class sentiment classification
* Deep Learning using LSTM
* BERT-based sentiment analysis
* Flask or FastAPI web application
* Streamlit interactive dashboard
* Real-time sentiment analysis
* Docker deployment
* REST API integration

---

## 🎯 Learning Outcomes

Through this project, you will learn:

* Text preprocessing techniques
* Natural Language Processing (NLP)
* TF-IDF Feature Extraction
* Machine Learning Classification
* Model Evaluation
* Data Visualization
* Model Serialization using Joblib
* Sentiment Prediction

---

## 👩‍💻 Author

**Nivishna S**

---


If you found this project useful, please consider giving it a ⭐ on GitHub. It helps others discover the project and motivates future improvements.
