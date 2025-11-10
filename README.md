# Information Retrieval Recommender System

This project implements a **content-based recommender system** as part of the *Information Retrieval* course assignment.  
It applies core IR techniques such as **TF-IDF vectorization** and **cosine similarity** to recommend semantically similar documents based on user queries or document content.

---

## Features
- Text preprocessing (tokenization, lowercasing, punctuation removal)
- TF-IDF vectorization for document representation
- Cosine similarity for ranking document relevance
- Evaluation metrics: Precision@K, Recall@K, and MAP@K


---

## How It Works
1. The text data (e.g., article titles or document abstracts) is preprocessed and converted into TF-IDF vectors.
2. Cosine similarity is computed between document vectors to measure semantic closeness.
3. The system ranks the top-K most similar documents for a given query or document ID.
4. Evaluation metrics such as Precision@K and MAP@K are used to assess retrieval effectiveness.



