## Data Link
 https://www.kaggle.com/datasets/saurabhshahane/fake-news-classification
## Features
Loads and processes a fake news dataset
Cleans and prepares text data for machine learning
Converts text into numerical features using CountVectorizer and/or TF-IDF
Trains classification models to predict fake or real news
Evaluates model performance using accuracy, precision, recall, and F1-score
Compares different machine learning approaches

## Technologies Used
Python
Pandas
NumPy
Scikit-learn
NLTK
CountVectorizer
TF-IDF Vectorizer
Logistic Regression
Random Forest

## How It Works
1. Load the fake news dataset.
2. Clean and preprocess the news text.
3. Split the data into training and testing sets.
4. Convert text into numerical vectors using CountVectorizer or TF-IDF.
5. Train machine learning classification models.
6. Test the models on unseen data.
7. Evaluate results using classification metrics.

## Project Purpose
The purpose of this project is to demonstrate how natural language processing can be used for text classification. Since the dataset contains labels for fake and real news, this is a supervised machine learning classification problem.

## Example Models
- Logistic Regression
- Random Forest Classifier
- Naive Bayes, if tested

## Evaluation Metrics
The project evaluates model performance using:

- Accuracy
- Precision
- Recall
- F1-score

## Limitations
- The model depends on the quality of the dataset.
- The model detects patterns in text, but it does not perform real-time fact-checking.
- The model may not perform as well on new articles that are very different from the training data.
