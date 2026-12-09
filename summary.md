# Email Spam Classifier - One-Page Summary

**Problem.** Classify an email body as spam (1) or ham (0) using Naive Bayes.

**Dataset.** SpamAssassin emails from Kaggle (`email_text.csv`): 5,640 emails, 4,072 ham and 1,568 spam (27.8% spam). The text is already lowercase and numbers are replaced by `escapenumber`. There were no missing values, empty texts, duplicates or conflicting labels, so all rows were used.

**Preprocessing.** Lowercase (safety step), words kept as letters and apostrophes, English stopwords removed but negations (`not`, `no`, ...) kept, `escapenumber` and URL pieces (`http`, `www`, `com`) kept. Stratified 80/20 split (`random_state=42`) before fitting any vectorizer; vectorizers are fitted on training text only inside a `Pipeline`.

**Models.** A: CountVectorizer + MultinomialNB. B: TF-IDF + MultinomialNB. C: binary CountVectorizer + BernoulliNB. D: 9 numeric features (length, word count, unique words, stopword ratio, number and URL tokens, etc.) + GaussianNB. Settings: `alpha=1.0`, `max_features=3000`, unigrams.

**Best result.** Experiment A on the 1,128-email test set: accuracy 97.25%, precision 0.9829, recall 0.9172, F1 0.9489, ROC-AUC 0.9853, with 5 false positives and 26 false negatives. Majority baseline accuracy is 72.16%.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| A | 0.9725 | 0.9829 | 0.9172 | 0.9489 |
| B | 0.9663 | 0.9539 | 0.9236 | 0.9385 |
| C | 0.9397 | 0.9184 | 0.8599 | 0.8882 |
| D | 0.5656 | 0.3451 | 0.6242 | 0.4444 |

**Three findings.**
1. Word counts (A) gave the best F1; binary presence (C) was weaker because it ignores repeated words. TF-IDF (B) had the best ROC-AUC (0.9957) but more false positives (14 vs 5).
2. GaussianNB on numeric features was weak (accuracy below the 72.16% baseline, 372 false positives): the features describe email size and shape, not words, and they are strongly skewed.
3. For the text models, missed spam (false negatives) was more common than wrongly flagged ham, e.g. 26 FN vs 5 FP for model A.

**Limitation.** The corpus is from 2002-2005 and comes from limited sources, so spam language has changed and these results do not show the model would work on current email. The project is for coursework only.
