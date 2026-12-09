# Email Spam Classifier (Naive Bayes)

Individual coursework project: classify an email body as **spam (1)** or **ham (0, legitimate)** using Naive Bayes.

**Author:** Sabrin

## Dataset
- Emails for spam or ham classification - SpamAssassin (Kaggle). File used: `email_text.csv` (5,640 emails: 4,072 ham, 1,568 spam).
- Source corpus: Apache SpamAssassin Public Mail Corpus (https://spamassassin.apache.org/old/publiccorpus/), Apache 2.0 licence. Collected in 2002-2005.
- Columns: `label` (1 = spam, 0 = ham) and `text` (lowercase email body, numbers replaced by `escapenumber`).
- The dataset file and full email bodies are **not** included in this repository. Message text remains copyrighted by the original senders.

## Target labels
0 = ham (legitimate email), 1 = spam.

## Methods
- Checks: missing values, empty text, duplicates, conflicting labels (nothing needed removal).
- 5 EDA plots with written observations.
- Preprocessing: lowercase, token pattern, stopword removal (negations kept), `escapenumber` and URL pieces kept.
- Stratified 80/20 split (`random_state=42`) before any vectorizer is fitted. Each text model is a scikit-learn `Pipeline`.
- Experiments:
  - A: CountVectorizer + MultinomialNB
  - B: TfidfVectorizer + MultinomialNB
  - C: CountVectorizer(binary=True) + BernoulliNB
  - D: 9 numeric email features + GaussianNB
- Settings: `alpha=1.0`, `max_features=3000`, unigrams only.

## Results (test set: 1,128 emails, spam = class 1)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| A: Count + MultinomialNB | 0.9725 | 0.9829 | 0.9172 | 0.9489 | 0.9853 |
| B: TF-IDF + MultinomialNB | 0.9663 | 0.9539 | 0.9236 | 0.9385 | 0.9957 |
| C: Binary + BernoulliNB | 0.9397 | 0.9184 | 0.8599 | 0.8882 | 0.9848 |
| D: Numeric + GaussianNB | 0.5656 | 0.3451 | 0.6242 | 0.4444 | 0.6262 |

Majority-class baseline accuracy: 0.7216. Best model: A.

## How to run
1. Download `email_text.csv` from the Kaggle dataset page above.
2. Put it in the same folder as the notebook (on Kaggle, attach it with **Add Input**).
3. Install packages: `pip install -r requirements.txt`
4. Open `email-spam-classifier-project.ipynb` and run all cells.

## Responsible use
Educational project only. Not a production email security system. It is not connected to any mailbox, and the corpus is old, so results do not show how it would work on current email.
