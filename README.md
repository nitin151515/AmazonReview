# Sentiment Analysis

A text sentiment analysis application that predicts whether user-provided text or a batch of CSV reviews express positive or negative sentiment. It uses an XGBoost classifier trained on Amazon Alexa review data, with a Flask prediction API and a Streamlit interface.

## Features

- Predict the sentiment of an individual text input.
- Upload a CSV file for bulk sentiment prediction.
- Download bulk predictions with a new `Predicted sentiment` column.
- View a Flask landing page.
- Use a REST-style `/predict` endpoint for text or file prediction.

## How It Works

1. Remove characters that are not letters.
2. Convert text to lowercase and split it into words.
3. Remove English stopwords and stem the remaining words with the Porter stemmer.
4. Transform text with a count vectorizer.
5. Normalize features with a MinMax scaler.
6. Predict sentiment with an XGBoost classifier.

For bulk predictions, the input CSV must contain a `Sentence` column. The API processes every row, adds the predicted sentiment, and returns the updated CSV.

## Project Structure

```text
Sentiment-Analysis-main/
|-- api.py                         # Flask API and prediction logic
|-- main.py                        # Streamlit user interface
|-- README.md                      # Project documentation
|-- requirements.txt               # Python dependencies
|-- Data/
|   |-- amazon_alexa.tsv           # Source Alexa review dataset
|   |-- SentimentBulk.csv          # Example bulk prediction input
|   `-- Predictions.csv            # Example prediction output
|-- Models/
|   |-- countVectorizer.pkl        # Trained CountVectorizer
|   |-- scaler.pkl                 # Trained MinMaxScaler
|   `-- model_xgb.pkl              # Trained XGBoost classifier
`-- templates/
    |-- landing.html               # Flask landing page
    `-- index.html                 # Additional HTML template
```

## Requirements

- Python 3.10 or later
- macOS, Linux, or Windows
- Internet access only if dependencies or NLTK data are not already installed

Main dependencies:

- Flask
- Streamlit
- pandas
- scikit-learn
- xgboost
- nltk
- matplotlib
- requests
- numpy
- seaborn
- wordcloud

## Installation

1. Open a terminal in the project directory:

```bash
cd /Users/nitinshukla15/Downloads/Sentiment-Analysis-main
```

2. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install the dependencies:

```bash
python3 -m pip install -r requirements.txt
```

4. Download the NLTK stopwords:

```bash
python3 -m nltk.downloader stopwords
```

On macOS, XGBoost may require the OpenMP runtime:

```bash
brew install libomp
```

## Running the Application

The Flask API and Streamlit interface run as separate processes.

### 1. Start the Flask API

```bash
python3 -m flask --app api.py run --host=127.0.0.1 --port=5000
```

The API is available at `http://127.0.0.1:5000`.

### 2. Start the Streamlit interface

Open another terminal, activate the environment if necessary, and run:

```bash
python3 -m streamlit run main.py --server.address=127.0.0.1 --server.port=8501
```

Open `http://127.0.0.1:8501` in a browser.

## Using the Interface

### Single-text prediction

1. Enter a sentence in the text field.
2. Click **Predict**.
3. The interface displays `Positive` or `Negative`.

Example:

```text
I love this product
```

### Bulk prediction

1. Choose a CSV file using the file uploader.
2. Ensure the CSV has a `Sentence` column.
3. Click **Predict**.
4. Download the generated `Predictions.csv`.

Example CSV:

```csv
Sentence
I really enjoy this device
The setup was frustrating
```

## API Endpoints

### `GET /`

Returns the Flask landing page.

### `GET /test`

Returns a service health message.

```bash
curl http://127.0.0.1:5000/test
```

### `POST /predict`

Predicts sentiment for text data or a CSV file.

Text prediction using form data:

```bash
curl -X POST \
  -d "text=I love this product" \
  http://127.0.0.1:5000/predict
```

Text prediction using JSON:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"text":"I love this product"}' \
  http://127.0.0.1:5000/predict
```

Bulk prediction:

```bash
curl -X POST \
  -F "file=@Data/SentimentBulk.csv" \
  http://127.0.0.1:5000/predict \
  --output Predictions.csv
```

## Data

The project includes Amazon Alexa review data in `Data/amazon_alexa.tsv`. The notebook `Data Exploration & Modelling.ipynb` contains the data exploration and model-development workflow.

The serialized model files in `Models/` must remain in their current directory because `api.py` loads them using relative paths.

## Troubleshooting

### `ModuleNotFoundError: No module named 'xgboost'`

```bash
python3 -m pip install xgboost
```

### XGBoost reports an OpenMP or `libomp` error on macOS

```bash
brew install libomp
```

### `Resource stopwords not found`

```bash
python3 -m nltk.downloader stopwords
```

### Streamlit cannot connect to predictions

Make sure Flask is running on port `5000` before opening or using Streamlit on port `8501`.

### Bulk upload fails

Verify that the CSV is readable and contains the exact `Sentence` column name.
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
- Enabled CSV-based bulk inference and downloadable prediction results.# AmazonReview
