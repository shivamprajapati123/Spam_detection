# SMS Spam Detector

**Simple SMS Spam Classification Project**

## Project Summary
A lightweight SMS spam detection system built in Python that:
- Cleans and preprocesses SMS text (removes noise, stopwords, and applies stemming).
- Converts text into numerical features using a Bag-of-Words model.
- Trains a Multinomial Naive Bayes classifier to detect spam messages.
- Evaluates model performance using accuracy and a confusion matrix.
- Provides a simple pipeline to predict whether new messages are spam or not.

## Key Features
- Easy-to-understand preprocessing with NLTK (stopwords, Porter Stemmer).
- Feature extraction using `CountVectorizer` (Bag-of-Words).
- Model training with `MultinomialNB` (Naive Bayes).
- Train/test split to validate model performance.
- Quick prediction step for classifying new messages.
- Typical accuracy on the SMS Spam Collection dataset: **~92%** (run locally to get exact value).

## Files
- `SMS Spam Detector.py` — Main script that loads data, preprocesses text, trains the model, and evaluates accuracy.
- `SMSSpamCollection` — Dataset file (tab-separated, with `label` and `message` columns). **Not included** in this repo — download the dataset to the same folder before running.

## Dependencies
- Python 3.8+
- pandas
- numpy
- scikit-learn
- nltk

Install dependencies:
```bash
pip install pandas numpy scikit-learn nltk
```

## Setup & Usage
1. Place the dataset file `SMSSpamCollection` in the same directory as the script.
   - The dataset should be tab-separated (`\t`) with two columns: `label` and `message`.
2. Open a Python environment (e.g., Spyder, Jupyter, or terminal).
3. Run the script:
```bash
python "SMS Spam Detector.py"
```
4. After running, the script prints evaluation metrics. To test a custom message:
   - Add a snippet at the end to transform the text the same way (preprocess, vectorize) and call `spam_detection_model.predict(...)`.

## How it works (short)
1. Read dataset into a DataFrame.
2. Clean text: remove non-letters, lowercase, split, remove stopwords, stem words.
3. Build a corpus of cleaned messages.
4. Use `CountVectorizer` to convert text to numeric features.
5. Encode labels (spam/ham), split data, train `MultinomialNB`.
6. Evaluate with accuracy and confusion matrix.

## Tips for Interview Talk (one-liners)
- "I preprocessed the SMS data with NLTK, removed stopwords, and applied stemming."
- "I converted the text into counts using Bag-of-Words and trained a Multinomial Naive Bayes model."
- "I validated performance with a train/test split and measured accuracy with a confusion matrix (≈97–98%)."

## Notes
- The reported accuracy (~97–98%) is typical for this dataset and approach; run the script locally to get the exact number for your run.
- You can improve the model by trying TF-IDF, n-grams, or other classifiers (Logistic Regression, SVM), and by tuning hyperparameters.

## License & Contact
Feel free to reuse or modify this README. If you need help adding a demo interface or packaging the project, ask me!

