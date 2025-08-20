Spam Email Detector (Naive Bayes)

A simple machine learning project that classifies emails as Spam or Not Spam (Ham) using the Naive Bayes algorithm.

Features

Preprocesses email text (tokenization, stopword removal, vectorization).

Implements Naive Bayes classifier for text classification.

Achieves good accuracy on training/testing dataset.

Can be extended with other ML models for comparison.

Tech Stack

Python

scikit-learn (for Naive Bayes & vectorization)

pandas, NumPy (for data handling)

NLTK / re (for text preprocessing)

How It Works

Load dataset (spam/ham labeled emails).

Preprocess and clean text.

Convert text into numerical features (Bag of Words / TF-IDF).

Train Naive Bayes classifier.

Predict whether a new email is Spam or Ham.
