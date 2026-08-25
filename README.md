# SPAM Email & SMS Detector 📧 Classification Model

A Machine Learning project for detecting Spam emails and SMS messages using NLP techniques and Naive Bayes classification.

## 📌 Features
- **Dataset**: UCI Machine Learning Repository SMS Spam Collection (5,574 messages labeled as `ham` or `spam`).
- **Text Vectorization**: `TfidfVectorizer` (TF-IDF) with English stop-words filtering and feature extraction.
- **Classification Model**: Multinomial Naive Bayes (`MultinomialNB`) from `scikit-learn`.
- **Evaluation**: Calculates Accuracy, Precision, Recall, and F1-Score classification metrics.
- **Custom Prediction**: Test custom text/email messages for spam detection.

## 📁 Repository Structure
```
├── spam.ipynb           # Jupyter Notebook containing dataset processing & model training
├── SMSSpamCollection    # Tab-separated dataset file
├── smsspamcollection.zip # Compressed dataset archive
├── readme               # Original dataset description & statistics
└── README.md            # Project documentation
```

## 🛠️ Requirements & Installation
Install the necessary Python packages:
```bash
pip install pandas scikit-learn requests
```

## 🚀 How to Run
Open and execute `spam.ipynb` in VS Code or Jupyter Notebook:
1. Download/extract dataset automatically via the notebook cell.
2. Vectorize text messages using TF-IDF.
3. Train the Multinomial Naive Bayes classifier.
4. Run custom test predictions on new messages.
