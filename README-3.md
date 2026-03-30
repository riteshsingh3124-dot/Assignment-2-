# Individual Assignment 2 

**Course:** DNSC 6330 — The Transparency Problem  
**Assignment:** Individual Homework 2 (Lecture 02)  

## What This Does

This notebook picks up from Assignment 1 and applies three explainability methods (SHAP, LIME, and DiCE counterfactuals) to a gradient-boosted tree model that predicts two-year recidivism using the COMPAS dataset.

## Notebook Steps

1. Load and clean the COMPAS data (same as Assignment 1)
2. Train a Logistic Regression and Gradient-Boosted Tree, compare performance by race
3. SHAP — beeswarm plot + waterfall plots for 4 key individuals (highest/lowest risk per racial group)
4. LIME — explanations for the same 4 individuals
5. Compare LIME vs SHAP and note where they agree or disagree
6. DiCE counterfactuals — what needs to change to flip each prediction, flag any immutable feature changes
7. 300-word governance memo for a court auditor

## How to Run

Open `Assignment_2.ipynb` in Google Colab and run the first cell to install packages:

pip install lime shap dice-ml

Data loads directly from the ProPublica GitHub URL so no local files are needed.

## Files

- `Assignment_2.ipynb` — Main notebook
- `README-3.md` — This file
