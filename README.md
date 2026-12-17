# Sentiment Analysis – Amazon Alexa Reviews

An end-to-end **Sentiment Analysis application** that classifies user reviews as Positive or Negative using an XGBoost machine learning model trained on Amazon Alexa review data.

The project combines NLP-based text preprocessing, feature extraction, machine learning, a Flask REST API, and a Streamlit interface to support both individual and bulk sentiment predictions.

## Key Features

- **Single Text Prediction:** Classifies user-provided text as Positive or Negative.
- **Bulk CSV Prediction:** Processes multiple reviews from an uploaded CSV file.
- **Prediction Export:** Generates downloadable CSV files with an additional `Predicted sentiment` column.
- **Flask REST API:** Provides endpoints for text-based and file-based predictions.
- **Streamlit Interface:** Offers an interactive interface for sentiment analysis.
- **Model Persistence:** Uses serialized preprocessing objects and a trained XGBoost model.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | XGBoost, Scikit-learn |
| NLP | NLTK, Porter Stemmer, Stopwords |
| Feature Extraction | CountVectorizer |
| Feature Scaling | MinMaxScaler |
| Backend | Flask, REST API |
| Frontend | Streamlit |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, WordCloud |
| Model Storage | Pickle (.pkl) |

## Machine Learning Workflow

1. **Text Cleaning:** Removes special characters and non-alphabetic characters.
2. **Lowercasing:** Converts all text into lowercase.
3. **Tokenization:** Splits sentences into individual words.
4. **Stopword Removal:** Removes commonly occurring English words using NLTK.
5. **Stemming:** Applies Porter Stemmer to reduce words to their root forms.
6. **Feature Extraction:** Converts text into numerical features using CountVectorizer.
7. **Feature Scaling:** Applies MinMaxScaler to normalize extracted features.
8. **Classification:** Uses a trained XGBoost classifier to predict sentiment.

## Project Architecture

```text
Sentiment-Analysis/
│
├── api.py
│   └── Flask API, preprocessing and prediction logic
│
├── main.py
│   └── Streamlit application interface
│
├── Data/
│   ├── amazon_alexa.tsv
│   ├── SentimentBulk.csv
│   ├── Predictions.csv
│   └── Data Exploration & Modelling.ipynb
│
├── Models/
│   ├── countVectorizer.pkl
│   ├── scaler.pkl
│   └── model_xgb.pkl
│
├── templates/
│   ├── landing.html
│   └── index.html
│
├── requirements.txt
└── README.md
```

## Application Workflow

```text
User Input / CSV Upload
         |
         v
   Streamlit Interface
         |
         v
      Flask API
         |
         v
   Text Preprocessing
         |
         v
   CountVectorizer
         |
         v
    MinMaxScaler
         |
         v
  XGBoost Classifier
         |
         v
 Positive / Negative
         |
         v
 Display / CSV Export
```

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Flask landing page |
| `/test` | GET | API health check |
| `/predict` | POST | Single-text or bulk CSV sentiment prediction |

The `/predict` endpoint supports:
- Form-based text input.
- JSON-based text input.
- CSV file uploads containing a `Sentence` column.

## Dataset

**Amazon Alexa Reviews Dataset**

- Contains customer reviews of Amazon Alexa products.
- Used for NLP preprocessing, exploratory data analysis, and model training.
- Supports binary sentiment classification.

The complete data exploration and model development process is documented in `Data Exploration & Modelling.ipynb`.

## Model Artifacts

The `Models/` directory contains the trained machine learning components:

- `countVectorizer.pkl` – Converts processed text into numerical features.
- `scaler.pkl` – Normalizes extracted features.
- `model_xgb.pkl` – Trained XGBoost sentiment classification model.

All three artifacts are required by the Flask prediction pipeline.

## Prediction Output

**Example input:**

| Sentence |
|---|
| I really enjoy this device |
| The setup was frustrating |

**Example output:**

| Sentence | Predicted sentiment |
|---|---|
| I really enjoy this device | Positive |
| The setup was frustrating | Negative |

## Project Highlights

- Developed an end-to-end NLP and machine learning pipeline.
- Integrated XGBoost for binary sentiment classification.
- Implemented reusable text preprocessing and feature transformation.
- Built a Flask API for model inference.
- Developed a Streamlit dashboard for interactive and batch predictions.
- Enabled CSV-based bulk inference and downloadable prediction results.