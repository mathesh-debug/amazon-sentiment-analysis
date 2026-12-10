# Amazon Product Review Sentiment Analysis

Classifies Amazon product reviews as positive or negative using Python and Scikit-learn.

## Steps
- Loads reviews from several product categories
- Cleans the text, removes duplicates and 3-star (neutral) reviews
- Splits the data 80/20, keeping the class ratio
- Converts text to TF-IDF features, including word pairs
- Compares Complement Naive Bayes, Logistic Regression and Linear SVM with cross-validation
- Evaluates the best model and predicts new reviews

## Results (Linear SVM, test data)
| Metric | Score |
|---|---|
| Accuracy | 95.8% |
| Macro F1 | 0.842 |
| F1, positive reviews | 0.977 |
| F1, negative reviews | 0.706 |

About 92% of test reviews are positive, so macro F1 is a fairer measure than accuracy.

## Limitations
- Negative reviews are rare in the data and harder to predict.
- Most reviews are about books.
- Mixed opinions and sarcasm can be misclassified.

## How to run
Upload `amazon_sentiment_analysis.ipynb` to Google Colab and select **Runtime > Run all**. The notebook downloads the data itself.

## Data source
Sample files from [KeithGalli/sklearn](https://github.com/KeithGalli/sklearn), taken from Julian McAuley's [Amazon product data](http://jmcauley.ucsd.edu/data/amazon/).

## Author
Mathesh M ([GitHub](https://github.com/mathesh-debug))
