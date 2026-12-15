# Counter-Speech Detection in Bengali Social Media

Course research project (CSC 4233, Section B, Group G12) on the PolCSBD dataset.
Given a parent comment and a reply, the model predicts whether the reply is
counter-speech or not. Replies are in Bengali script, Latin script, or mixed.

## What was done (midterm)

- Dataset audit: 10,021 pairs, 505 removed (conflicting labels, exact and
  Unicode-equivalent duplicates), 9,516 cleaned pairs.
- Parent groups kept together in every split so the same thread cannot leak
  between train and test (4,917 groups, zero overlap).
- Baselines compared: BoW, TF-IDF and Word2Vec with Naive Bayes and
  Logistic Regression, plus preprocessing ablations.
- Nested grouped cross-validation (5 outer x 3 inner folds):
  macro-F1 0.7277. Script-wise, mixed-script replies were the hardest.

## Still to do (final)

- BanglaBERT / mBERT / XLM-R fine-tuning on the same grouped folds.
- Annotation pilot with inter-annotator agreement.
- Script-invariance and parent-sensitivity tests.

Raw dataset text is not included here. PolCSBD is on Mendeley Data
(DOI 10.17632/ddvzpjkws7.2).

What I learned: most of the work was not the model. It was checking the
data for duplicates and leakage before trusting any score.
