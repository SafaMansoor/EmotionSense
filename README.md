# EmotionSense – Text-Based Emotion Detection

A Deep Learning-powered application that identifies human emotions from text using a **Bidirectional Gated Recurrent Unit (BiGRU)** neural network. The application takes a text input, predicts the underlying emotion, and returns confidence scores for all six emotion categories through an interactive web interface.

## Overview

Understanding emotions in written communication is an important application of Natural Language Processing (NLP). EmotionSense uses a trained BiGRU model to analyze textual input and classify it into one of six emotion categories.

The application processes user input, applies text preprocessing, converts words into numerical sequences using a trained tokenizer, and passes the padded sequences to the deep learning model for prediction.

## Features

- **Six-Class Emotion Classification:** Detects six different emotions from textual input.
- **BiGRU Deep Learning Model:** Uses a Bidirectional GRU architecture to capture contextual information from both directions of a text sequence.
- **Text Preprocessing:** Cleans input text by converting it to lowercase, removing apostrophes, special characters, and unnecessary whitespace.
- **Probability Distribution:** Returns confidence scores for all six emotion categories.
- **Emotion Indicators:** Displays corresponding emojis for predicted emotions.
- **Interactive Web Interface:** Provides a user-friendly interface for submitting text and viewing predictions.
- **REST API:** Uses FastAPI to expose prediction and health-check endpoints.

## Emotion Categories

The model classifies text into the following six categories:

| Emotion | Indicator |
|---|---|
| Sadness | 😢 |
| Joy | 😄 |
| Love | ❤️ |
| Anger | 😠 |
| Fear | 😨 |
| Surprise | 😲 |

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| NLP | Text Tokenization, Sequence Padding |
| Model Architecture | Bidirectional GRU (BiGRU) |
| Backend | FastAPI |
| Data Processing | NumPy, Regular Expressions |
| Data Serialization | Pickle |
| Frontend | HTML, CSS, JavaScript |

## Model Workflow

The application follows the workflow below:

1. **Text Input:** The user enters a sentence through the web interface.
2. **Text Preprocessing:** Converts text to lowercase and removes unnecessary characters and whitespace.
3. **Tokenization:** Converts words into numerical sequences using the trained tokenizer.
4. **Sequence Padding:** Pads or truncates sequences to a fixed length of 50 tokens.
5. **Model Prediction:** The processed sequence is passed to the trained BiGRU model.
6. **Emotion Classification:** The model generates probability scores for all six emotion categories.
7. **Result Display:** The application identifies the emotion with the highest probability and displays its confidence score alongside the complete probability distribution.

## Project Structure

```text
sentiment-predictor/
│
├── Artifacts/
│   ├── BiGRU_Model.keras
│   └── tokenizer.pkl
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── final.ipynb
├── main.py
├── requirements.txt
└── runtime.txt
```

*Note: The structure above describes the main application components. Static filenames and artifact availability may vary with the repository version.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SafaMansoor/sentiment-predictor.git
```

### 2. Navigate to the Project Directory

```bash
cd sentiment-predictor
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

Start the FastAPI server using Uvicorn:

```bash
uvicorn main:app --reload
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

## API Endpoints

The application provides the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the web application |
| GET | `/health` | Checks server and model loading status |
| POST | `/predict` | Predicts the emotion of the submitted text |

### Prediction API Example

**Endpoint:**
```text
POST /predict
```

**Request Body:**
```json
{
    "text": "I feel so happy and excited"
}
```

**Response:**
```json
{
    "text": "I feel so happy and excited",
    "predicted_emotion": "joy",
    "confidence": 0.95,
    "all_probabilites": {
        "sadness": 0.01,
        "joy": 0.95,
        "love": 0.02,
        "anger": 0.005,
        "fear": 0.005,
        "surprise": 0.01
    }
}
```

*The response values above are illustrative examples, not reported evaluation results.*

## Model Artifacts

The application requires two trained artifacts:

- **BiGRU_Model.keras:** The trained deep learning model responsible for emotion classification.
- **tokenizer.pkl:** The fitted tokenizer used to convert input text into numerical sequences.

Both artifacts are loaded when the FastAPI application starts.

## Future Improvements

- Experiment with LSTM, CNN, and Transformer-based architectures.
- Improve model performance through hyperparameter tuning.
- Add model evaluation metrics such as Precision, Recall, F1-score, and Confusion Matrix.
- Extend the application to support multilingual emotion detection.
- Improve prediction explainability and contextual understanding.

## Learning Outcomes

This project demonstrates practical implementation of:

- Natural Language Processing and text preprocessing.
- Sequence-based deep learning.
- Bidirectional recurrent neural networks.
- Model serialization and deployment.
- REST API development using FastAPI.
- Integration of a trained deep learning model with a web application.

## Author

**Safa Mansoor**

GitHub: [@SafaMansoor](https://github.com/SafaMansoor)

---

If you find this project interesting, consider giving the repository a ⭐ on GitHub!
