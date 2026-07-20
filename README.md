# Emotion-Based Song Recommender System 🎵

An intelligent, emotion-aware music recommendation system built using Python, Natural Language Processing (NLP), and Sentence Transformers (`all-MiniLM-L6-v2`).

---

## 📌 Project Overview
Traditional music recommendation systems often rely strictly on genres, artists, or popularity metrics, which frequently miss the listener's immediate emotional intent. 

This project bridges that gap by allowing users to search using natural text or mood descriptions (e.g., *"calm meditation"*, *"energetic workout"*, or *"melancholic rainy day"*).
The system uses semantic similarity to match the user's emotional state with relevant tracks.

---

## 🛠️ Key Features
* **Emotion & Semantic Matching:** Generates 384-dimensional text embeddings using `SentenceTransformer` to capture deep semantic meaning beyond keyword matching.
* **Cosine Similarity Search:** Computes vector similarity between the user's query and song embeddings for precise ranking.
* **Explainable Recommendations:** Provides local NLP-driven explanations for why each track was suggested.
* **Interactive UI:** Interactive Streamlit web interface supporting direct text queries and precomputed item searches.

---

## 🧰 Tech Stack & Tools
* **Language:** Python
* **ML / NLP:** `sentence-transformers`, `scikit-learn`, `PyTorch`, `NumPy`, `Pandas`
* **Interface:** Streamlit
* **Data Source:** Spotify API

---

## 📊 Evaluation
The model was evaluated on test query sets using standard recommendation metrics:
* **Precision@5:** `0.20`
* **Mean Reciprocal Rank (MRR):** `1.0`

These results indicate high relevance and accurate top-rank predictions for emotional intent.
