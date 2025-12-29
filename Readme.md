# COMP30027 Assignment 2: Feature Analysis for Tweets Sentiment Classification

## Project Overview
This project focuses on sentiment analysis of tweets using machine learning techniques. The goal is to classify tweets into positive, negative, or neutral sentiments based on their content. The assignment involves feature analysis and model development using the provided training and test datasets.

## Files in the Repository
- `COMP30027-Assignment2-feature_analysis.ipynb`: Jupyter Notebook containing the feature analysis, data preprocessing, model training, and evaluation for the sentiment classification task.
- `Train.csv`: Training dataset with tweet IDs, tweet text, and sentiment labels (positive, negative, neutral).
- `Test.csv`: Test dataset with tweet IDs and tweet text (without labels, for prediction).
- `Readme.md`: This file, providing project documentation.

## Dataset Description
- **Training Data** (`Train.csv`): Contains labeled tweets for model training. Each row includes:
  - Tweet ID
  - Tweet text
  - Sentiment label (positive, negative, or neutral)
- **Test Data** (`Test.csv`): Contains unlabeled tweets for model evaluation. Each row includes:
  - Tweet ID
  - Tweet text

The datasets consist of real-world tweets covering various topics, including politics, entertainment, sports, and social issues. Note that some tweets may contain sensitive or controversial content.

## Requirements
To run the notebook, ensure you have the following installed:
- Python 3.x
- Jupyter Notebook
- Libraries: pandas, numpy, scikit-learn, nltk, matplotlib, seaborn (install via `pip install pandas numpy scikit-learn nltk matplotlib seaborn`)

## Usage
1. Clone or download the repository.
2. Open `COMP30027-Assignment2-feature_analysis.ipynb` in Jupyter Notebook.
3. Run the cells sequentially to perform data loading, preprocessing, feature extraction, model training, and evaluation.
4. The notebook includes sections for:
   - Exploratory Data Analysis (EDA)
   - Feature Engineering (e.g., TF-IDF, sentiment lexicons)
   - Model Building (e.g., using classifiers like SVM, Random Forest, or Neural Networks)
   - Performance Metrics and Visualization

## Key Features Analyzed
- Text preprocessing: Tokenization, stopword removal, stemming/lemmatization.
- Feature extraction: Bag-of-Words, TF-IDF, n-grams, sentiment scores.
- Model evaluation: Accuracy, precision, recall, F1-score on the test set.