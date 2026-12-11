# Malicious URL classification

![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.10-F7931E?logo=scikitlearn&logoColor=white)

A classical machine-learning pipeline that classifies URLs as **benign**,
**defacement**, **phishing** or **malware** from the URL string alone.

Exam project for the *Machine Learning* course (Prof. Battista Biggio), MSc in
Computer Engineering, Cybersecurity and Artificial Intelligence, University of
Cagliari, A.Y. 2025/2026.

## Results

Held-out test set of 6,000 URLs (30% of a stratified 20,000-URL subset):

| Model | Accuracy | Balanced accuracy | Macro F1 |
| --- | ---: | ---: | ---: |
| Lexical features (17) + k-NN, baseline | 86.7% | 79.5% | 81.5% |
| **Character 3–5-gram TF-IDF + linear SVM** | **93.5%** | **88.1%** | **90.5%** |

Over 5 repeated stratified splits the selected model reaches 93.6% ± 0.2%
accuracy.

Per-class results of the selected model:

| Class | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| benign | 0.943 | 0.980 | 0.961 |
| defacement | 0.951 | 0.976 | 0.963 |
| phishing | 0.863 | 0.709 | 0.779 |
| malware | 0.979 | 0.860 | 0.916 |

Accuracy hides the main weakness: almost 3 phishing URLs out of 10 are missed,
and phishing accounts for 256 of the 387 test errors. For a security filter,
that is the number to improve first.

## Method

1. **Cleaning.** Before any split we remove 10,072 duplicate URLs and the
   6 URLs that appear with two different labels. This way the same URL can
   never end up in both the training and the test set.
2. **Subset.** We draw a stratified subset of 20,000 URLs that keeps the class
   proportions of the cleaned data.
3. **Protocol.** We split the data 70/30, stratified. We pick hyperparameters
   with 5-fold cross-validation on the training set only, using scikit-learn
   `Pipeline` objects. Scalers and TF-IDF vocabularies are therefore fitted
   inside each fold.
4. **Baseline.** 17 handcrafted lexical features (lengths, counts of
   special characters, IP host, …), scaled with `MinMaxScaler`, classified with
   k-NN (k chosen by cross-validation).
5. **Selected model.** Character 3–5-gram TF-IDF (10,000 features) with a
   linear SVM (C chosen by cross-validation).
6. **Evaluation.** We report accuracy, balanced accuracy, macro F1, the
   confusion matrix, repeated splits and an error analysis.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# download malicious_phish.csv into data/ (see data/README.md)
jupyter notebook malicious_url_classification.ipynb
```

The full notebook runs in under a minute on a laptop.

## Validation

We re-ran the notebook from scratch on the original dataset before
publishing it:

- **Stale numbers.** The saved copy reported results (for example k = 5 and
  87.1% accuracy for the baseline) that no longer matched what the code
  produces with current library versions. The conclusions now use the
  numbers from the executed run.
- **Malformed URLs.** The feature extractor now handles URLs that Python's
  URL parser rejects (for example unbalanced brackets in the host), so it
  cannot crash on other data. Quick checks of the feature map are in the
  notebook.
- **Class proportions.** The notebook said the subset keeps the original
  class proportions. It actually keeps those of the cleaned data: cleaning
  removes mostly duplicated malware URLs, which drop from 5.0% to 3.7%.
- **Optimistic repeated splits.** The repeated-split estimate reuses the C
  chosen on the first split, so it is slightly optimistic. The notebook now
  says so, and the held-out score remains the reference.

## Author

Davide Mastromatteo ([@Dadimaster](https://github.com/Dadimaster))
