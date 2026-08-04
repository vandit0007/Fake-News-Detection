# 📰 Fake News Classifier

This project implements a **machine learning-based approach** to classify news articles as **real** or **fake**.
It relies on **NLP preprocessing techniques** and traditional classifiers instead of deep learning.

---

## 📊 Features

* **Text preprocessing** with:

  * Tokenization, stopword removal, stemming & lemmatization
  * Bag-of-Words and TF-IDF vectorization
* **Machine learning models**:

  * Logistic Regression
  * Linear SVM (SGD Classifier)
* **Evaluation metrics**:

  * Accuracy
  * Precision, Recall, F1-score (via `classification_report`)
* **Visualization**:

  * Training accuracy over epochs
  * Training loss over epochs

---

## 🚀 Getting Started

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/fake-news-classifier.git
   cd fake-news-classifier
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:

   ```bash
   jupyter notebook Categorizing-Fake-News.ipynb
   ```

---

## 📌 Future Improvements

* Add a confusion matrix for deeper error analysis
* Try ensemble methods (e.g., Random Forest, XGBoost)
* Expand dataset for better generalization

---

## 🏷️ License

This project is open-source and available under the MIT License.
