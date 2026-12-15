# MovieMatch+ — Content-Based Movie Recommender

MovieMatch+ is a content-based movie recommendation application. It recommends movies similar to a selected title by comparing textual features derived from movie metadata. The Streamlit interface displays recommendations with movie posters retrieved from the TMDB API.

- **Live application:** https://huggingface.co/spaces/prasadduvvuri/moviematch-plus
- **Project article:** https://medium.com/@durgaprasad_47163/building-a-production-ready-movie-recommender-system-with-mlops-3b99329a961b

## Project overview

The recommender uses the TMDB 5000 Movies and Credits datasets. It combines information about each movie into a text representation and compares movies using cosine similarity.

## How it works

1. **Data preparation:** Movie and credits datasets are merged using the movie title.
2. **Metadata extraction:** Genres, keywords, the first three cast members, directors and movie overview are extracted.
3. **Tag creation:** The selected metadata fields are combined into a single text field for each movie.
4. **Text processing:** Text is tokenized and lemmatized using NLTK.
5. **Vectorization:** Scikit-learn's `CountVectorizer` converts the tags into numerical feature vectors, using up to 5,000 features and English stop-word removal.
6. **Similarity calculation:** Cosine similarity is calculated between movie vectors.
7. **Recommendation:** The application retrieves the most similar movies, excluding the selected movie itself.

## Application features

- Select a movie from the available dataset.
- Receive up to five content-based recommendations.
- View movie posters retrieved from the TMDB API.
- Use a Streamlit interface to explore recommendations.

## Technology stack

- **Language:** Python
- **Data processing:** Pandas, NumPy
- **Text processing:** NLTK
- **Feature extraction:** Scikit-learn CountVectorizer
- **Similarity:** Cosine similarity
- **Application:** Streamlit
- **Movie posters:** TMDB API

## Repository structure

```text
Movie-Recommender-System/
├── app.py
├── data/
├── artifacts/
│   ├── movies.pkl
│   ├── similarity.pkl
│   └── vectorizer.pkl
├── src/
│   └── components/
│       ├── data_ingestion.py
│       ├── feature_engineering.py
│       └── model_trainer.py
├── config/
├── params.yaml
├── requirements.txt
└── README.md
```

The Streamlit application loads the serialized movie data and similarity matrix from the `artifacts/` directory.

## Run the application locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Duvvuridurgaprasad28/Movie-Recommender-System-.git
   cd Movie-Recommender-System-
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv env
   ```

   Windows:

   ```bash
   env\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source env/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Set your TMDB API key as an environment variable named `TMDB_API_KEY`. The application reads this value through `python-dotenv`; do not commit API keys to the repository.

5. Ensure the required serialized files, including `artifacts/movies.pkl` and `artifacts/similarity.pkl`, have been generated.

6. Start the application:

   ```bash
   streamlit run app.py
   ```

## Limitations

- **Keyword-based representation:** CountVectorizer captures word frequency and overlap; it does not understand deeper semantic relationships between movie descriptions.
- **No user personalization:** Recommendations are based on movie content, not an individual's viewing history or preferences.
- **Dataset coverage:** Recommendations are limited to movies represented in the dataset.
- **Memory usage:** The similarity matrix is precomputed and stored in memory, which may become expensive as the catalogue grows.
- **Title matching:** The current application expects the selected title to match a title in the available dataset.

## Possible future improvements

- Explore sentence embeddings for semantic similarity.
- Introduce personalized or hybrid recommendations using user preferences and viewing history.
- Evaluate recommendation quality with suitable ranking metrics and user feedback.
- Investigate more memory-efficient similarity search for larger catalogues.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
