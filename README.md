AI Skincare Irritation Classification Tool

This project builds an AI model that predicts whether a skincare product is safe or irritating based solely on its ingredient list. It also identifies true irritant ingredients and ranks them by frequency and hazard level.

Developer:
Florencia Selman
--------------------------------

📌 Project Overview
-------------------------------

Many skincare users struggle to interpret long, complex ingredient lists. This project uses machine learning and ingredient-level hazard analysis to automate irritation classification.

The pipeline includes:

Dataset cleaning

Ingredient text preprocessing

Hazard-based product labeling

TF-IDF vectorization

Logistic Regression classification

Extraction of known irritants

Frequency + hazard ranking analysis

-----------------------------------


📁 Files Included

| File                                  | Description                            |
| ------------------------------------- | -------------------------------------- |
| `project.ipynb`                       | Main Google Colab notebook             |
| `cosmetics_labeled.csv`               | Dataset with ingredient lists + labels |
| `AI_Skincare_Classification_Tool.pdf` | Final slide deck                       |
| `README.md`                           | Documentation                          |


⚙️ Methods
------------------------------------------------------------------------
1. Text Cleaning

Ingredient lists were cleaned by removing:

Brand names

URLs

Marketing language

Numbers and punctuation

Whitespace redundancy

2. Labeling

Each product was labeled as Safe or Irritating based on presence of known irritants and hazard scores.

3. Model Training

A Logistic Regression model was trained using TF-IDF features.

Train/test split: 80/20

Accuracy: ~85.7%

Strong recall for irritating products

4. Irritant Ingredient Analysis

A custom dictionary of irritants (fragrance, alcohol denat, essential oils, citral, limonene, etc.) was used to extract ingredient-level insights.

------------------------------------------------------------------------------

📊 Key Results
-------------------------------------------------------------------------

The model correctly identifies most irritating products.

False positives were more common than false negatives (safer for skincare).

Most common irritants across the dataset:

Phenoxyethanol

Fragrance

Linalool

Limonene

Citronellol

Highest hazard scores:

Alcohol denat, citral, menthol, essential oils


🚀 Future Work
---------------------------------------------------------------------

Add more ingredient hazard references

Include concentration-level information

Build a small web app where users can paste ingredient lists

📫 Contact
---------------------------------------------------------

Florencia Selman
Email: fselman2020@fau.edu
