# Movie Recommender System

Content-based movie recommender with a Streamlit UI. Pick a title and the app returns similar movies using a precomputed similarity matrix, then loads posters from TMDB.

## Setup

The pickled movie table and similarity matrix are stored with Git LFS. Install Git LFS before cloning, or run `git lfs pull` after clone.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export TMDB_API_KEY=your_tmdb_api_key
streamlit run app.py
```

Get a TMDB API key from [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api).

## How it works

1. Load the movie metadata and cosine-similarity matrix from the pickle files
2. Find the selected title in the movie table
3. Rank the nearest titles from the similarity row
4. Fetch posters from TMDB and show the top matches in a grid

## Stack

Python, Streamlit, pandas, TMDB API
