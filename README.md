# Movie Recommendation & Discovery App (`MoFind`)

An interactive movie discovery and recommendation web application built with Python, Pandas, the OMDb API, and Gradio. Users can filter top-rated movies by genre, cast/director, MPA age rating, and IMDb/critic scores, track watched movies, generate random picks, and analyze polarizing films.

## Submission Details
* **Repository URL:** `https://github.com/cod608/movie-recommender-engine`
* **Final Release / Commit:** Release `v1.0` (Commit: `871cafc`)
* **Access:** Public repository

## Team Members
* **Marcus:** Data loading, cleaning, and OMDb API enrichment (`US_Rating`)
* **Cristian:** Filtering engine, summary statistics, polarizing score gap analysis, and watched-list state logic
* **Matthew:** Interactive multi-tab Gradio user interface and dark-theme movie card rendering


## Repository Structure
```text
movie-recommender-engine/
├── README.md
├── requirements.txt
├── MoFind (1).ipynb
└── data/
    └── movies_with_ratings.csv
Dependencies
This project requires Python 3.8+ and the following libraries (listed in requirements.txt):

pandas

numpy

requests

matplotlib

gradio

gdown

Setup & Installation
Option A: Run in Google Colab (Recommended)
Open Google Colab and select File > Open notebook > GitHub, then search for cod608/movie-recommender-engine and open MoFind.ipynb (or upload MoFind.ipynb directly).

(Optional) To re-run the OMDb API enrichment step from scratch, add your API key in Colab's Secrets tab (key icon on the left sidebar) named OMDB_API_KEY. Otherwise, the notebook automatically loads the pre-enriched dataset (movies_with_ratings.csv).

Option B: Run Locally
Clone this repository:

Bash
git clone [https://github.com/cod608/movie-recommender-engine.git](https://github.com/cod608/movie-recommender-engine.git)
cd movie-recommender-engine
Install the required dependencies:

Bash
pip install -r requirements.txt
Launch Jupyter Notebook or JupyterLab:

Bash
jupyter notebook "MoFind.ipynb"
