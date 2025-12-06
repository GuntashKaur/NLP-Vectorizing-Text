# Text Vectorization in NLP — Bag of Words & TF-IDF

This repository contains a clear, step-by-step explanation of how to convert raw text into numerical
representations for machine learning using two foundational NLP techniques:

- **Bag of Words (CountVectorizer)**
- **TF-IDF (Term Frequency–Inverse Document Frequency)**

The project includes conceptual explanations, Python examples, and sample outputs to help beginners
understand how text data is transformed before training NLP models.

---

## 📘 Why Vectorization?

Machine learning models cannot understand raw text — they require **numerical input**.

Vectorization bridges this gap by converting words into numbers while retaining important information
about their presence, frequency, and relevance.

This project demonstrates:

- How Bag of Words counts word occurrences  
- How TF-IDF assigns importance based on word rarity  
- How to implement both using scikit-learn  
- How to visualize the results with pandas DataFrames  

---

## 🧱 Techniques Covered

### ✔ **1. Bag of Words (CountVectorizer)**

Bag of Words represents text based on **word frequency**.  
It ignores grammar and word order but provides a simple, effective way to convert text into numbers.

Key concepts:
- Each document becomes a row
- Each unique word becomes a column
- Values represent word counts (or binary presence)

### ✔ **2. TF-IDF (TfidfVectorizer)**

TF-IDF improves Bag of Words by weighting words based on:
-- Term Frequency (TF): how often a word appears in a document
-- Inverse Document Frequency (IDF): how rare it is across all documents

This gives higher importance to unique, meaningful words and lowers weight for
common words like the, is, are, etc.


By using this repository, you will be able to:
-- Understand why numerical representation is essential in NLP
-- Apply CountVectorizer to create Bag of Words
-- Apply TfidfVectorizer to build TF-IDF matrices
-- Interpret matrices and understand document-word relationships
-- Prepare text for machine learning models








