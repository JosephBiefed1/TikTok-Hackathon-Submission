# TikTok Policy Violation Detection

## Project Overview

This project aims to detect policy violations in TikTok reviews using natural language processing (NLP) and machine learning techniques. The workflow includes data cleaning, feature extraction, label inference using LLMs, and training a classifier to identify violations such as advertisement, profanity, spam, privacy leaks, and sentiment inconsistency.

## Setup Instructions

1. **Clone the repository**
2. Run TikTokHack.ipynb
3. **Download NLTK resources**

   - https://mcauleylab.ucsd.edu/public_datasets/gdrive/googlelocal/
   - https://www.kaggle.com/datasets/denizbilginn/google-maps-restaurant-reviews

## How to Reproduce Results

1. **Open the notebook**

   - Use VS Code or Jupyter to open `TikTokHack.ipynb`.
2. **Run all cells sequentially**

   - The notebook loads the dataset, cleans text, extracts features, applies LLM-inferred labels, and trains a classifier.
3. **Review outputs**

   - Key outputs include data samples, label distributions, and model evaluation metrics.
4. **Modify or extend**

   - You can adjust the code to use different datasets, features, or models as needed.

## Data Files

- `dataset/review-other.csv`: Raw review data.
- `dataset_w_inference/reviews_with_llm_inference.csv`: Reviews with LLM-inferred policy violation labels.

## Notes

- The project uses ChatGPT for label inference (see `dataset_w_inference`).
- Some labels (e.g., privacy leaks, spam) may be excluded due to low sample counts.
- For reproducibility, random seeds are set in sampling and model training steps.
