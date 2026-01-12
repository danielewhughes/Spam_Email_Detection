# Spam Email Detection

This project builds a **machine‑learning model** capable of classifying emails as **Spam** or **Ham (Not Spam)** using natural‑language text features.  
The entire workflow — preprocessing, feature extraction, model training, evaluation, and predictions — is contained in a single Jupyter Notebook:

**`Spam_Email_Detection.ipynb`**

---

## Project Overview

Spam emails pose security risks, waste user time, and often contain phishing or malicious content.  
This project demonstrates how machine‑learning techniques can be used to automatically detect spam messages based on textual features extracted from email content.

### Key Steps Included in the Notebook
- Load and inspect the dataset  
- Clean and preprocess raw text  
- Tokenisation and Padding
- Build a deep learning model using sequential architecture
- Train the model using EarlyStopping and ReduceLROnPlateau callbacks
- Evaluate performance

---

## Requirements

- Python 3.8+
- pandas
- numpy
- string
- scikit‑learn
- sklearn
- tensorflow
- wordcloud
- matplotlib / seaborn
- nltk (for NLP preprocessing)
- jupyter

