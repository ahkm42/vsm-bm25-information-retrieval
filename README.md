# VSM & BM25: Classical Information Retrieval

From-scratch implementations and comparative evaluation of two classical information retrieval models: **Vector Space Model (VSM)** and **Okapi BM25**.

The project explores document representation, relevance scoring, document ranking, and retrieval evaluation, with an emphasis on understanding and implementing the underlying algorithms without relying on pre-built information retrieval libraries.

## Overview

This project implements two foundational approaches to information retrieval:

- **Vector Space Model (VSM):** Represents documents and queries as TF-IDF-weighted vectors and ranks documents using cosine similarity.
- **Okapi BM25:** Implements probabilistic relevance scoring with inverse document frequency, document-length normalization, and tunable parameters.

Both models are evaluated on the same retrieval task to compare their effectiveness using standard information retrieval metrics.

## Implementation

### 1. Vector Space Model (VSM)

The VSM implementation includes:

- Text preprocessing and vocabulary construction.
- Term Frequency (TF) and Inverse Document Frequency (IDF) calculation.
- TF-IDF document and query vector construction.
- Cosine similarity computation.
- Top-5 document retrieval.

### 2. Okapi BM25

The BM25 implementation includes:

- Term frequency and document frequency calculation.
- BM25 inverse document frequency.
- Average document length calculation.
- Document-length normalization.
- BM25 relevance scoring.
- Grid search for hyperparameter optimization.

The parameters \(k_1\) and \(b\) are tuned using the validation set.

**Selected parameters:**

| Parameter | Value |
|---|---:|
| \(k_1\) | 1.0 |
| \(b\) | 0.8 |

## Evaluation

Both models are evaluated on the test set using three standard information retrieval metrics:

| Metric | Description |
|---|---|
| Precision@5 | Fraction of the top 5 retrieved documents that are relevant. |
| Recall@5 | Fraction of all relevant documents retrieved within the top 5. |
| Mean Average Precision (MAP) | Mean of the average precision scores across queries. |

### Results

| Metric | VSM | BM25 |
|---|---:|---:|
| Precision@5 | **0.2867** | 0.2600 |
| Recall@5 | **0.1433** | 0.1300 |
| MAP | **0.2336** | 0.2299 |

### Observations

VSM achieved slightly higher scores across all three evaluation metrics on the test set.

Although BM25 incorporates document-length normalization and additional scoring parameters, it did not outperform the TF-IDF-based VSM implementation in this particular experiment.

These results illustrate how retrieval effectiveness depends on the dataset, preprocessing choices, and model configuration rather than model complexity alone.

## Dataset

The project includes separate validation and test datasets.

- **Validation set:** Used for BM25 hyperparameter selection.
- **Test set:** Used for final evaluation and comparison of both retrieval models.

Neither VSM nor BM25 requires a conventional model-training phase. Both operate using statistics calculated directly from the document collection.

## Technologies

- Python
- Pandas
- Jupyter Notebook
- Python Standard Library (`math`, `json`, `collections`)

## Project Structure

```text
vsm-bm25-information-retrieval/
│
├── data/
│   ├── test/
│   │   ├── passages.json
│   │   ├── questions.json
│   │   └── judg.json
│   │
│   └── val/
│       ├── passages.json
│       ├── questions.json
│       └── judg.json
│
├── retrieval_from_scratch.ipynb
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- pip

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/vsm-bm25-information-retrieval.git
cd vsm-bm25-information-retrieval
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Running the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook retrieval_from_scratch.ipynb
```

Run the notebook cells to reproduce the implementations and evaluation.

## Implementation Notes

- Core VSM and BM25 algorithms are implemented manually rather than through libraries such as `scikit-learn` or `rank-bm25`.
- BM25 hyperparameters are selected using validation data.
- Final model comparison is performed on a separate test set.
- No conventional model-training phase is required for either retrieval approach.

---

**Topics:** Information Retrieval · Vector Space Model · TF-IDF · Okapi BM25 · Document Ranking · Hyperparameter Optimization · Evaluation Metrics