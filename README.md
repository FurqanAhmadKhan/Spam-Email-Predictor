# Spam Email Detector

A machine learning-based spam email classifier that uses Natural Language Processing (NLP) and Random Forest algorithm to detect spam emails with ~96.7% accuracy.

## Features

- Text preprocessing with stemming and stopword removal
- Bag-of-words vectorization using CountVectorizer
- Random Forest classifier for spam detection
- Interactive email classification

## Requirements

```
pandas
numpy
joblib
nltk
scikit-learn
```

## Installation

1. Clone this repository
2. Install the required packages:
```bash
pip install pandas numpy joblib nltk scikit-learn
```

## Dataset

The project uses `spam_ham_dataset.csv` which contains labeled email data:
- Spam emails (label_num = 1)
- Ham/legitimate emails (label_num = 0)

## How It Works

1. **Text Preprocessing**: Emails are cleaned by removing punctuation, converting to lowercase, removing stopwords, and applying Porter stemming
2. **Vectorization**: Text is converted to numerical features using CountVectorizer (bag-of-words)
3. **Model Training**: Random Forest classifier is trained on 80% of the data
4. **Evaluation**: Model achieves approximately 96.7% accuracy on test data
5. **Prediction**: New emails can be classified as spam or ham

## Usage

Open and run the Jupyter notebook `Spam_email_detector.ipynb`:

```bash
jupyter notebook Spam_email_detector.ipynb
```

The notebook will:
- Load and preprocess the dataset
- Train the Random Forest model
- Save the trained model as `spam_model.pkl`
- Save the vectorizer as `vectroizer.pkl`
- Prompt you to enter an email for classification

## Model Performance

The trained model achieves approximately **96.7% accuracy** on the test set.

## Output Files

- `spam_model.pkl`: Trained Random Forest classifier
- `vectroizer.pkl`: Fitted CountVectorizer for text transformation

## License

This project is open source and available for educational purposes.
**Demon**

![Demo File](https://github.com/user-attachments/assets/9b31f78a-e31e-441c-9c10-1afb38f3085c)
