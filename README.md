# imdb-sentiment-analysis
End-to-End NLP project using IMDB reviews.TF-IDF,Logistic Regression and an interactive Gradio application.

<div align="center">

# 🎬 IMDb Movie Review Sentiment Analysis

### Turning Movie Reviews into Insights with Machine Learning

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/NLP-TF--IDF-2EA44F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ML-Logistic_Regression-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deployment-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
</p>

**An end-to-end Natural Language Processing project that leverages Machine Learning to classify movie reviews into Positive and Negative sentiments.**

<br/>

<a href="https://imdb-sentiment-analysis-str.streamlit.app/">
  <img src="https://img.shields.io/badge/🚀_EXPLORE_LIVE_DEMO-Click_Here-brightgreen?style=for-the-badge" />
</a>

<a href="https://github.com/shwetavanarse/imdb-sentiment-analysis">
  <img src="https://img.shields.io/badge/VIEW_SOURCE_CODE-GitHub-black?style=for-the-badge&logo=github" />
</a>

</div>

---

## 📌 Project Overview

Understanding customer opinions is essential for businesses, entertainment platforms and decision-makers.

Movie reviews contain valuable insights into audience experiences and preferences. However, manually analysing large volumes of textual feedback can be time-consuming.

This project implements a Machine Learning-based sentiment classification system that automatically analyses IMDb movie reviews and predicts whether the expressed opinion is **Positive or Negative**.

Using Natural Language Processing techniques, TF-IDF feature extraction and Logistic Regression, the application transforms unstructured text into meaningful sentiment predictions.

The trained model is integrated into an interactive Streamlit application, allowing users to enter movie reviews and receive predictions instantly.

### 🎯 Project Objectives

- Develop an automated sentiment classification system.
- Apply NLP techniques to preprocess textual data.
- Convert text into numerical features using TF-IDF.
- Build a classification model using Logistic Regression.
- Generate predictions for previously unseen movie reviews.
- Deploy the trained model through an interactive web application.

---

## 🌐 Live Application

Try the deployed application without installing anything locally.

<div align="center">

### 🚀 Experience Sentiment Analysis in Action

[**OPEN LIVE STREAMLIT APPLICATION →**](https://imdb-sentiment-analysis-str.streamlit.app/)

</div>

### Application Capabilities

- Enter custom movie reviews.
- Analyse textual sentiment.
- Predict Positive or Negative sentiment.
- View prediction probability scores.
- Interact with the trained machine learning model through a simple interface.

---

## ⚙️ Project Workflow

The project follows a structured Natural Language Processing and Machine Learning pipeline.

```text
             IMDb Movie Reviews
                     |
                     ▼
              Data Collection
                     |
                     ▼
              Text Preprocessing
                     |
                     ▼
          HTML & Special Character Removal
                     |
                     ▼
             Text Normalization
                     |
                     ▼
              TF-IDF Vectorizer
                     |
                     ▼
           Logistic Regression Model
                     |
                     ▼
             Sentiment Prediction
                     |
              ┌──────┴──────┐
              ▼             ▼
           Positive      Negative
              |             |
              └──────┬──────┘
                     |
                     ▼
             Streamlit Interface
                     |
                     ▼
              Final Prediction
```

---

## 🧠 Methodology

### 1. Text Preprocessing

Raw textual reviews may contain HTML tags, special characters and inconsistent formatting.

The preprocessing process includes:

- Removing HTML tags using BeautifulSoup.
- Converting text into lowercase.
- Removing unwanted characters using Regular Expressions.
- Cleaning and normalizing textual information.

### 2. TF-IDF Vectorization

**Term Frequency–Inverse Document Frequency (TF-IDF)** converts textual reviews into numerical feature representations.

It assigns importance to words based on their frequency within a document and their distribution across the document collection.

This enables the machine learning algorithm to identify meaningful textual patterns.

### 3. Logistic Regression Classification

Logistic Regression is used to classify movie reviews into two sentiment categories.

The model learns relationships between the extracted textual features and sentiment labels to generate predictions.

**Classification Categories:**

- 🟢 Positive Sentiment
- 🔴 Negative Sentiment

### 4. Model Serialization

The trained machine learning model and fitted TF-IDF vectorizer are saved using Joblib.

This allows the Streamlit application to load previously trained components and generate predictions without retraining the model whenever a user opens the application.

### 5. Application Deployment

The trained model is integrated into a Streamlit application and deployed online.

Users can submit their own movie reviews and interact with the prediction system through a web interface.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| NLP | Natural Language Processing |
| Text Preprocessing | BeautifulSoup, Regular Expressions |
| Feature Extraction | TF-IDF Vectorization |
| Machine Learning | Scikit-learn |
| Classification Algorithm | Logistic Regression |
| Model Serialization | Joblib |
| Web Framework | Streamlit |
| Development Environment | Jupyter Notebook / Google Colab |

---

## 📂 Project Structure

```text
imdb-sentiment-analysis/
│
├── app.py
│
├── model.joblib
│
├── tfidf.joblib
│
├── requirement.txt
│
├── .gitignore
│
├── .devcontainer/
│
└── README.md
```

| File | Description |
|---|---|
| `app.py` | Streamlit application for sentiment prediction |
| `model.joblib` | Serialized trained Logistic Regression model |
| `tfidf.joblib` | Saved TF-IDF vectorizer |
| `requirement.txt` | Project dependency specifications |
| `.gitignore` | Files excluded from Git tracking |
| `README.md` | Project documentation |

---

## 🚀 Installation & Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/shwetavanarse/imdb-sentiment-analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd imdb-sentiment-analysis
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirement.txt
```

### Step 5: Launch the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

---

## 📊 Key Concepts Demonstrated

This project demonstrates practical implementation of:

| Concept | Application |
|---|---|
| Natural Language Processing | Processing unstructured textual data |
| Text Preprocessing | Cleaning and normalizing movie reviews |
| Feature Engineering | TF-IDF feature extraction |
| Supervised Learning | Training a sentiment classification model |
| Binary Classification | Positive vs. Negative sentiment |
| Model Deployment | Integrating ML models with Streamlit |
| Model Serialization | Saving and loading models using Joblib |

---

## 💡 Key Learnings

Working on this project helped me gain practical experience in:

- Understanding end-to-end NLP workflows.
- Processing and cleaning unstructured textual data.
- Implementing TF-IDF vectorization.
- Building machine learning classification models.
- Understanding prediction probabilities.
- Saving and loading trained models using Joblib.
- Integrating machine learning models with Streamlit.
- Deploying a machine learning application for real-world interaction.

---

## 🔮 Future Enhancements

Potential improvements to explore:

- Compare Logistic Regression with Naive Bayes, Random Forest and Support Vector Machines.
- Experiment with Word Embeddings and advanced NLP techniques.
- Add detailed model evaluation using Accuracy, Precision, Recall and F1-score.
- Implement model explainability to understand important sentiment-related features.
- Improve the user interface and application experience.
- Explore advanced transformer-based sentiment classification models.

---

## 👩‍💻 About the Developer

<div align="center">

### Shweta Vanarse

**BCA Graduate | Data Analytics & Machine Learning Enthusiast**

Passionate about transforming data into meaningful insights and developing practical solutions using Data Analytics, Machine Learning and Artificial Intelligence.

</div>

<p align="center">
<a href="https://github.com/shwetavanarse">
<img src="https://img.shields.io/badge/GitHub-Shweta_Vanarse-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://www.linkedin.com/in/shweta-vanarse-aa82313b/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
</a>
</p>

---

<div align="center">

### ⭐ Thank You for Visiting!

If you find this project interesting, consider giving the repository a star.

**Built with Python, Machine Learning & a passion for continuous learning.**

</div>
