# Comparative Topic Modeling on Scientific Abstracts

This project compares the performance of two topic modeling techniques—**BERTopic** and **Llama 3.2**—on two distinct datasets of scientific paper abstracts: one from **ArXiv** and one from **Scopus**.

**Confidentiality Note:** The Scopus dataset and related scripts are omitted as they were privately provided by the professor. Due to privacy and proprietary restrictions, only the methodology and the arXiv implementation are public.

## Project Structure
├── arxiv_dataset.csv # API extracted <br> 
├── Scopus_Scimago_DEM.csv # Before preprocessing<br>
├── scopus_dataset.csv # Post processing <br>
├── dataset_processing.ipynb # Downloads and prepares ArXiv + Scopus datasets <br>
├── topic_modeling_arxiv.ipynb # Topic modeling and evaluation on ArXiv dataset <br>
├── topic_modeling_scopus.ipynb # Topic modeling and evaluation on Scopus dataset <br>
├── models/ <br>
│ ├── arxiv/ # BERTopic model artifacts for ArXiv <br>
│ └── scopus/ # BERTopic model artifacts for Scopus <br>
├── outputs/ <br>
│ ├── arxiv/ # Intermediate and final CSVs for ArXiv <br>
│ └── scopus/ # Intermediate and final CSVs for Scopus <br>
└── README.md

## Datasets

- **ArXiv Dataset**: Retrieved via public API using a keyword-based query (i.e., `"machine learning"`). Filtered and cleaned using custom heuristics.
- **Scopus Dataset**: Provided externally as a CSV by the instructor. Preprocessed to extract and normalize abstracts, and drop rows with missing abstract.

## Goals

- Compare how well **BERTopic**, **Zero-Shot Llama 3** models assign meaningful topics to scientific abstracts.
- Analyze **failure cases**, **lexical similarity** and **semantic similarity** between methods.
- Retain and extend early exploratory analyses conducted using BERTopic.


## Notebooks Overview

### 1. `dataset_processing.ipynb`

- Queries ArXiv via API and loads Scopus dataset.
- Cleans, filters, and saves both datasets to CSV format.

### 2. `topic_modeling_arxiv.ipynb` & `topic_modeling_scopus.ipynb`

- Apply BERTopic and LLM-based topic extraction.
- Export one topic per document in a human-readable format.
- Compute similarity between methods.

## Models & Outputs

- Trained **BERTopic model and parameters** are saved in `models/arxiv/` and `models/scopus/`.
- CSV outputs and intermediate results (e.g., topic, topic probabilities) are saved in `outputs/arxiv/` and `outputs/scopus/`.

## Environment

Notebooks are executed on **Google Colab** with **T4 GPU**

## Reproducibility of the Study

Run notebooks in this order:

1. `dataset_processing.ipynb`
2. `topic_modeling_arxiv.ipynb`
3. `topic_modeling_scopus.ipynb` (optional)

**Note:** the notebooks are self sufficient.

## © License
Educational use only — part of a university course project.


University of Trento — Applied Natural Language Processing a.a. 2024-2025
