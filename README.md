# 🎬 Content-Based Movie Recommender System

A content-based movie recommendation web application built with **Python**, **Scikit-Learn**, and **Streamlit**. Given a selected movie from the TMDB 5000 dataset, the app recommends the top 5 most similar movies along with their official posters fetched dynamically via the TMDB API.

App Link : https://cineverse-sjha.streamlit.app/

## ✨ Features

* **Content-Based Filtering:** Recommends movies based on cosine similarity across combined metadata features (genres, keywords, overview, cast, and crew).
* **Interactive Web Interface:** Searchable movie dropdown and clean 5-column poster grid powered by Streamlit.
* **Dynamic Poster Fetching:** Integrates with The Movie Database (TMDB) REST API using a persistent `requests.Session` with automatic retry logic and graceful fallback placeholders.
* **Optimized Storage & Performance:** Uses `float16` precision with `gzip` compression (`similarity.pkl.gz`) and `@st.cache_data` for fast startup and lightweight deployment.



## 🛠️ Tech Stack

* **Frontend:** Streamlit
* **Data Manipulation & ML:** Pandas, NumPy, Scikit-Learn (`CountVectorizer`, `cosine_similarity`)
* **API & Networking:** Requests, urllib3, TMDB API
* **Serialization & Compression:** Pickle, Gzip


## 📂 Project Structure

```text
Movie_Recommendations_System/
├── app.py                 # Main Streamlit application
├── movie_dict.pkl         # Preprocessed movie metadata dictionary (IDs & titles)
├── similarity.pkl.gz      # Compressed cosine similarity matrix (float16)
├── requirements.txt       # Python dependencies
├── .gitignore             # Ignored files and virtual environments
└── README.md              # Project documentation
