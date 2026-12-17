<h1 align="center">🎵 Music Recommendation System</h1>

<p align="center">
  <b>Type a song — get five songs that <i>feel</i> like it.</b><br>
  A content-based recommender over song lyrics, with a Streamlit web GUI and live Spotify artwork.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/ML-TF--IDF%20%2B%20Cosine%20Similarity-8a64a6" alt="TF-IDF cosine similarity">
  <img src="https://img.shields.io/badge/API-Spotify%20Web%20API-1DB954?logo=spotify&logoColor=white" alt="Spotify API">
</p>

---

## ✨ How It Works

```mermaid
flowchart LR
    A[📝 Song lyrics text] --> B[Clean + tokenize + stem]
    B --> C[TF-IDF vectors]
    C --> D[Cosine similarity matrix]
    D --> E[🎧 Top-5 similar songs]
    E --> F[🖼️ Spotify album covers]
```

1. **Train** (`Model Training.ipynb`) — load the Spotify Million Song dataset, sample 5,000 songs, clean the `text` (lyrics) column, tokenize and stem it with NLTK, build TF-IDF vectors, and compute the cosine-similarity matrix.
2. **Save artifacts** — the notebook produces `df.pkl` (songs dataframe) and `similarity.pkl` (similarity matrix).
3. **Serve** (`app.py`) — the Streamlit GUI loads those pickles, takes a song name, ranks the most similar songs, and fetches each song's album cover live from the Spotify Web API.

## 🗂️ Repository Structure

```text
music_recomendation_system/
├── Model Training.ipynb   # Data prep + TF-IDF + similarity training
├── app.py                 # Streamlit GUI (loads df.pkl & similarity.pkl)
└── README.md
```

> The generated `df.pkl` and `similarity.pkl` are **not committed** — run the notebook to create them next to `app.py`.

## 🚀 Run It

```bash
git clone https://github.com/abdelfattahaboud/music_recomendation_system.git
cd music_recomendation_system

pip install pandas scikit-learn nltk matplotlib seaborn streamlit spotipy
```

1. **Get the dataset** — download `spotify_millsongdata.csv` from [Kaggle: Spotify Million Song Dataset](https://www.kaggle.com/datasets/notshrirang/spotify-million-song-dataset/data) and place it beside `Model Training.ipynb`.
2. **Train** — run `Model Training.ipynb` top to bottom. It samples 5,000 songs and writes `df.pkl` + `similarity.pkl`.
3. **Add your Spotify credentials** — create an app at [Spotify for Developers](https://developer.spotify.com/dashboard) and configure its Client ID/Secret (see the security note below).
4. **Launch the GUI:**

   ```bash
   streamlit run app.py
   ```

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python · Jupyter |
| NLP / ML | NLTK (tokenization + Porter stemming), scikit-learn TF-IDF, cosine similarity |
| Web GUI | Streamlit |
| Artwork | Spotify Web API via Spotipy (album-cover lookup) |
| Data | Spotify Million Song dataset (Kaggle) |

## 📝 Good to Know

- Song lookup is **exact-title based** — type a song title exactly as it appears in the dataset. Unknown titles will error.
- Recommendations come from the 5,000-song sample used in training, not the full million-song dataset.
- The notebook downloads the NLTK `punkt` tokenizer on first run (internet required, as it is for the Spotify API).

> [!WARNING]
> **Never hardcode/commit API secrets.** Configure Spotify credentials through environment variables or Streamlit secrets (e.g. `.streamlit/secrets.toml`, kept out of git). If a client secret was ever committed to a public repo, rotate it in the Spotify Developer Dashboard.

---

<p align="center"><sub>Content-based music recommendations — TF-IDF · Streamlit · Spotify</sub></p>
