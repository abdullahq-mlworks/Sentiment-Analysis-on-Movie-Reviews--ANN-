## 🧠 Sentiment Analysis on Movie Reviews (ANN)
Sentiment analysis is a Natural Language Processing (NLP) task used to determine whether a text expresses a positive or negative opinion.
This project uses an Artificial Neural Network (ANN) with an Embedding layer to classify IMDB movie reviews.

---

## 🔎 Overview

* Objective: Classify movie reviews as **Positive** or **Negative**.
* Dataset: IMDB Dataset (25,000 training + 25,000 testing reviews).
* Workflow:

  1. Data Loading (IMDB dataset from Keras).
  2. Data Preprocessing (Padding sequences to fixed length).
  3. Model Building (Embedding + ANN using Keras Sequential API).
  4. Model Training with validation data.
  5. Evaluation using Accuracy & Loss.
  6. Prediction on custom review.

---

## 📂 Project Structure
Sentiment-Analysis-on-Movie-Reviews-(ANN)/
- Sentiment Analysis.ipynb   # Jupyter Notebook
- requirements.txt          # Dependencies
- README.md                 # Project Documentation

---

## ⚙️ Installation
Clone the repository and install dependencies:
git clone https://github.com/abdullahq-mlworks/Sentiment-Analysis-on-Movie-Reviews--ANN-.git
cd Sentiment-Analysis-on-Movie-Reviews-(ANN)
pip install -r requirements.txt

---

## 🧾 Dataset
- Type: Text (Movie Reviews)
- Vocabulary Size: Top 10,000 most frequent words
- Preprocessing:
  * Reviews converted into integer sequences
  * Padding applied (max length = 500)
- Source: Keras IMDB dataset

---

## 🤖 Model
- Algorithm: Artificial Neural Network (ANN) with Embedding
- Architecture:
  1. Embedding Layer (10,000 → 16-dimensional vectors)
  2. Flatten Layer
  3. Dense Layer (16 neurons, ReLU)
  4. Output Layer (1 neuron, Sigmoid)
- Compilation:
  * Optimizer: Adam
  * Loss: Binary Crossentropy
  * Metric: Accuracy

---

## 📊 Results
- Model achieves good accuracy on test data (~85–88% depending on training).
- Embedding layer helps convert text into dense vector representation.
- Model successfully distinguishes positive vs negative sentiment.

---

## 📈 Output
* Training & Validation Accuracy
* Training & Validation Loss
* Prediction output (Positive / Negative review)

---

## 🧪 Example Prediction
Input review → Converted → Padded → Predicted:
* Output > 0.5 → Positive Review
* Output < 0.5 → Negative Review

---

## 🚀 Future Work
* Replace ANN with LSTM/GRU for better sequence understanding
* Use pre-trained embeddings (Word2Vec, GloVe)
* Hyperparameter tuning
* Deploy model using Streamlit / Flask
* Build real-time sentiment analyzer

---

## 📦 Requirements
Main libraries used:
- numpy
- tensorflow
- keras

---