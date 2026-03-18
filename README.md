# Large Language Model Fine-Tuning for News Article Categorization

## Author
Suyog Shrestha

Data Science & Business @ Knox College - June 2027

---

## Overview

This project fine-tunes **DistilBERT**, a state-of-the-art transformer model, on the **AG News** dataset from HuggingFace to classify news articles into 4 categories:
- World
- Sports
- Business
- Sci/Tech

The project demonstrates the complete NLP fine-tuning lifecycle: dataset loading, preprocessing, tokenization, model training, and evaluation using the HuggingFace Transformers and Datasets libraries.

---

## How to Run This Project

To run the notebook:
1. Clone the repository
2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3. Launch Jupyter Notebook
4. Run all cells sequentially in:
    - `FineTuning.ipynb`

> **Note:** A GPU is strongly recommended for training. The Trainer API will automatically detect and use a GPU if available. Training on CPU will be significantly slower.

---

## Dataset

The **AG News** dataset is loaded directly from HuggingFace:
- **Training samples:** 120,000 news articles
- **Test samples:** 7,600 news articles
- **Classes:** World, Sports, Business, Sci/Tech
- **Fields:** `text` (article headline + description), `label` (integer 0-3)

The training set is further split 90/10 into train and validation sets:
- **Train:** 108,000 samples
- **Validation:** 12,000 samples
- **Test:** 7,600 samples

---

## Modeling Approach

The problem is formulated as a **multi-class text classification task** with 4 output classes.

The model used is **DistilBERT** (`distilbert-base-uncased`), a distilled version of BERT that is:
- 40% smaller than full BERT
- 60% faster to train
- Retains ~97% of BERT's performance

Fine-tuning was performed using the **HuggingFace Trainer API** with the following configuration:

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Learning Rate | 5e-5 |
| Epochs | 3 |
| Batch Size | 16 |
| Warmup Steps | 500 |

---

## Key Findings and Evaluation

Model performance was evaluated using:
1. Accuracy
2. Weighted F1-Score
3. Confusion Matrix

**Per-class observations from the confusion matrix:**
- **Sports** was the easiest class to identify, with the fewest misclassifications
- **World** showed strong performance with minor overlap with Business
- **Business/Sci/Tech** had the highest confusion between each other, likely due to tech company coverage appearing in both categories

---

## Future Work

Potential extensions of this project include:
- Fine-tuning a larger model such as `roberta-base` or `bert-base-uncased` for improved accuracy
- Experimenting with lower learning rates and more epochs to reduce Business/Sci/Tech confusion
- Deploying the model as a REST API using FastAPI or a Streamlit web application
- Extending to more fine-grained news classification datasets