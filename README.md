# Spam Detection using Machine Learning
This project builds a machine learning model to classify SMS messages as either **spam** or **ham (not spam)**. The goal was to understand how basic NLP techniques can be used to process text data and make predictions.

## What I did
- Cleaned and preprocessed raw text data (lowercasing, removing punctuation)
- Converted text into numerical features using **TF-IDF**
- Trained a **Naive Bayes** model for classification
- Also tested **Logistic Regression** to compare performance
- Evaluated both models using accuracy
- Tested the model on custom input messages

## Dataset
I used the SMS Spam Collection dataset from Kaggle, which contains labeled messages as either spam or ham.

## Results
- Naive Bayes Accuracy: 0.9569 ≈ 0.957
- Logistic Regression Accuracy: 0.9560 ≈ 0.956
Naive Bayes performed slightly better, which makes sense since it works well with word frequency-based features like TF-IDF.

## Example
Input: "Congratulations! You won a free ticket"
Output: 
Prediction: Spam 🚨

## Tech Stack
- Python  
- pandas  
- scikit-learn  

## What I learned
This project helped me understand:
- How to apply Python to a real-world dataset instead of just theoretical examples  
- How text data is converted into numerical form using TF-IDF  
- How different models can perform differently on the same dataset  
- Why Naive Bayes is commonly used for text classification  
- How to go through a full machine learning workflow from preprocessing to evaluation  

## How to run
1. Open the notebook `spam_classifier.ipynb`
2. Run all cells
3. Try changing the sample input to test your own messages
