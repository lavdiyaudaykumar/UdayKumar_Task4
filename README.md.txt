# Email/SMS Spam Detection with Machine Learning

## Objective
The objective of this project is to build a Natural Language Processing (NLP) binary classifier capable of distinguishing between spam emails/messages and legitimate (ham) ones. 

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **NLP & Text Processing:** NLTK, Regular Expressions (`re`)
* **Machine Learning:** Scikit-Learn (TF-IDF, Multinomial Naive Bayes, Support Vector Machines)
* **Data Visualization:** Matplotlib, Seaborn, WordCloud
* **Environment:** Jupyter Notebook

## Dataset
* **Source:** Kaggle / UCI Machine Learning Repository (SMS Spam Collection Dataset).
* **Format:** The dataset contains a set of SMS messages in English, tagged as either "ham" (legitimate) or "spam".

## Project Workflow
1. **Data Loading & Exploration:** Checked class distributions and visualized the imbalance between spam and ham messages.
2. **Text Preprocessing:** 
   * Converted text to lowercase.
   * Removed punctuation and special characters.
   * Tokenized text and removed English stopwords.
   * Applied Lemmatization using NLTK's `WordNetLemmatizer` to reduce words to their base form.
3. **Feature Extraction:** Utilized **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert text data into numerical feature vectors.
4. **Model Training:** 
   * Split the data into 80% training and 20% testing sets.
   * Trained a **Multinomial Naive Bayes** classifier (industry standard for text classification).
   * Trained a **Support Vector Machine (SVM)** classifier as an alternative model.
5. **Evaluation:** Evaluated both models using Accuracy, Precision, Recall, F1-Score, and Confusion Matrices. 
6. **Data Visualization:** Generated WordClouds to visualize the most frequent words in both spam and ham categories.

## Key Insights
* **Recall's Importance:** In the context of spam detection, high recall is crucial to ensure the vast majority of actual spam is caught and filtered out. However, precision is also heavily prioritized to prevent false positives (flagging important emails as spam).

## Results
* **Multinomial Naive Bayes:** 
  * Accuracy: [Insert your NB Accuracy here]
  * F1-Score: [Insert your NB F1-Score here]
* **Support Vector Machine (SVM):** 
  * Accuracy: [Insert your SVM Accuracy here]
  * F1-Score: [Insert your SVM F1-Score here]

---
*This project was completed as Task 4 for [Insert course/program name if applicable, or remove this line].*