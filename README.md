# Named Entity Recognition (NER) from News Articles

This project demonstrates Named Entity Recognition (NER) on news articles using spaCy and the CoNLL-2003 English dataset.

## Features

- Loads and prepares the CoNLL-2003 dataset via KaggleHub.
- Applies NER using spaCy's `en_core_web_sm` and `en_core_web_lg` models.
- Compares results between models.
- Adds custom rule-based entities using spaCy's `EntityRuler`.
- Visualizes entities with spaCy's `displacy`.
- Exports extracted entities to a CSV file.

## Setup

1. Install dependencies:
    ```sh
    pip install spacy kagglehub pandas matplotlib seaborn
    python -m spacy download en_core_web_sm
    python -m spacy download en_core_web_lg
    ```

2. Run the notebook:
    - Open `Named Entity Recognition (NER) from News Articles.ipynb` in Jupyter or VS Code.
    - Execute cells sequentially.

## Files

- `Named Entity Recognition (NER) from News Articles.ipynb`: Main notebook.
- `extracted_entities.csv`: Output file with extracted entities.

## Usage

- Modify the rule-based patterns in the notebook to add custom entities.
- Change visualization slices for different document portions.

## Dataset

- Uses [CoNLL-2003 English version](https://www.kaggle.com/datasets/alaakhaled/conll003-englishversion) via KaggleHub.