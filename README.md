# BERT Sentiment Analysis

A Jupyter notebook demonstrating how to prepare text data for a sentiment-analysis workflow with the official `bert-base-uncased` tokenizer.

## Current Scope

This project currently implements the **BERT preprocessing stage**:

1. Loads the Hugging Face `bert-base-uncased` tokenizer.
2. Cleans escaped Unicode punctuation in text.
3. Tokenizes training, validation, and test datasets.
4. Applies padding and truncation to a maximum length of 128 tokens.
5. Displays a complete token-level inspection of the first training example.

The notebook is not yet a trained sentiment classifier. It prepares data in BERT's expected format, including `[CLS]`, `[SEP]`, `[PAD]`, input IDs, and attention masks.

## Notebook Output Example

The example tweet is converted into WordPiece tokens and 128 input positions. A sample with 38 real tokens has 90 padded positions.

The displayed values show:

- **WordPiece tokens**, including subwords prefixed with `##`
- **Input IDs**, the numeric vocabulary values used by BERT
- **Attention masks**, where `1` means the token is real and `0` means padding

## Project Files

- `BERT_Sentiment_Analysis.ipynb` - BERT tokenizer preprocessing and token inspection example.
- `requirements.txt` - Python dependencies required by the notebook.

## Installation

```bash
python -m pip install -r requirements.txt
```

Open `BERT_Sentiment_Analysis.ipynb` in Jupyter Notebook or JupyterLab.

The notebook requires `train_ds`, `val_ds`, and `test_ds` to be available as Hugging Face Dataset objects with a `text` column.
