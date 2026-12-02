# SMS Spam Detection

An NLP course project that classifies SMS messages as `spam` or `ham` using TF-IDF features and Multinomial Naive Bayes. It compares the classifier with an always-ham baseline and tests the effect of disabling lowercasing.

## Requirements

- Python 3.10 or later
- Internet access for the first run, to download the dataset from UCI

## Run

From this directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python src\run_experiment.py
```

### Google Colab

Upload `SMS_Spam_Detection_Colab.ipynb` to [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**. The notebook downloads the UCI dataset and saves metrics, plots, split indices, and categorized test errors under `outputs/`.

For a minimal version that prints the metrics and sample errors without saving files or images, use `SMS_Spam_Detection_Simple.ipynb`.

The script downloads and caches the UCI dataset under `data\raw\`, creates a stratified 80/20 split with seed `42`, fits all models on the training partition, evaluates them on the held-out test partition, and writes the following files to `outputs\`:

- `metrics.json` — class counts, precision/recall/F1, and confusion matrices
- `metadata.json` — dataset source, hash, split settings, and duplicate handling
- `split_indices.csv` — saved train/test membership
- `errors.csv` — every mistake made by the primary model
- `confusion_matrix.png` and `model_comparison.png` — figures for the report



## Method and evaluation

The proposed model uses word-level TF-IDF with unigrams and bigrams (`min_df=2`) and a Multinomial Naive Bayes classifier (`alpha=1.0`). The controlled feature comparison changes only `lowercase` (`True` vs. `False`); both runs use the same split and classifier settings. The baseline always predicts `ham`.

Spam is the positive class. Precision, recall, and F1 are reported for spam, alongside accuracy and the confusion matrix. The dataset is checked for duplicate texts before splitting: exact repeated rows are represented once, and any text that appears with conflicting labels is excluded. Counts for these checks are recorded in `metadata.json`.

## Data and citation

Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84. The dataset is licensed under CC BY 4.0; retain attribution when redistributing it.


