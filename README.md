# movie-recommender-engine
# Movie Recommendation & Discovery App

An interactive movie discovery and recommendation web application built with Python, Pandas, the OMDb API, and Gradio. Users can filter top-rated movies by genre, cast/director, MPA age rating, and IMDb/critic scores, track watched movies, generate random picks, and analyze polarizing films.

## Team Members
* **Marcus:** Data loading, cleaning, and OMDb API enrichment (`US_Rating`)
* **Cristian:** Filtering engine, summary statistics, polarizing score gap analysis, and watched-list state logic
* **Matthew:** Interactive multi-tab Gradio user interface and dark-theme movie card rendering

---

## Dependencies

This project requires Python 3.8+ and the following libraries (listed in `requirements.txt`):
* `pandas`
* `numpy`
* `requests`
* `matplotlib`
* `gradio`
* `gdown`

---

## Setup & Installation

### Option A: Run in Google Colab (Recommended)
1. Upload `movie_recommendation_app.ipynb` to [Google Colab](https://colab.research.google.com/) (or open it directly from GitHub via **File > Open notebook > GitHub**).
2. *(Optional)* To re-run the OMDb API enrichment step from scratch, add your API key in Colab's **Secrets** tab (key icon on the left sidebar) named `OMDB_API_KEY`. Otherwise, the notebook automatically loads the pre-enriched dataset (`movies_with_ratings.csv`).


