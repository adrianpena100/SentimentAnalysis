# Spotify Sentiment Analysis Project

This project explores a large Spotify track dataset to understand what makes songs popular, how music trends look across time, and what the “emotional tone” of hit songs looks like when you analyze their lyrics.

It has two main parts:

## 1) Spotify Metadata Exploration

Using two CSV datasets (`spotify_data clean.csv` and `track_data_final.csv`), the project builds a single merged dataset containing track-level and artist-level information, including:

- Track popularity (0–100)
- Explicit vs non-explicit labels
- Artist popularity and follower counts
- Artist genres (when available)
- Album type (album / single / compilation)
- Release dates
- Track duration (minutes + milliseconds)

After merging and cleaning, the project uses visualizations to answer questions like:

- What does the distribution of popularity look like?
- How many songs are explicit vs non-explicit?
- Which artists appear most often in the dataset?
- Which genres are most common?
- How have track durations changed across release years?
- How many tracks are released per year in this dataset?

The goal of this section is to describe the dataset at a high level and identify patterns in popularity, artists, genres, and time.

## 2) Lyrics + Sentiment Story on the Top 500 Tracks

After the metadata overview, the project narrows its focus to the **Top 500 most popular tracks** (by `track_popularity`) and asks a different kind of question:

**What are the biggest songs actually “saying,” emotionally?**

Because lyrics aren’t included in the original Spotify metadata files, the project:

1. Selects the Top 500 tracks from the merged dataset.
2. Fetches lyrics using the Genius API (via the `lyricsgenius` library).
3. Saves lyrics to a cache file (`top500_lyrics.csv`) so the API does not need to be hit repeatedly.
4. Merges the lyrics back into the Top 500 track metadata.
5. Runs sentiment analysis using **VADER**, producing:
   - `neg`, `neu`, `pos` scores
   - a `compound` sentiment score in the range [-1, 1]
6. Labels each song as **positive**, **neutral**, **negative**, or **unknown** (missing lyrics), based on standard VADER thresholds.

With those sentiment scores, the project tells a data-driven story using plots and summaries:

- **Overall mood of the Top 500** (how many skew positive vs negative)
- **Sentiment over time** (average compound sentiment by release year)
- **Genre-level mood** (which common genres skew happier or darker)
- **Mood vs popularity** (whether sentiment correlates with popularity even inside the Top 500)

## Bonus Modeling Experiments

To go beyond descriptive plots, the project also includes two lightweight modeling-style experiments:

- **PCA “mood map”**: compresses sentiment features (plus popularity) into 2D to visualize clusters of tracks by emotional tone.
- **Logistic regression**: tests whether sentiment scores and release year can predict whether a track lands in the **top popularity quartile**. This serves as a sanity check on whether lyrical mood alone has real predictive power.

## Conclusion

- Spotify metadata can reveal clear structural trends (explicitness, album types, genre frequency, track duration changes over time).
- When focusing on the Top 500, most songs skew positive in lyrical sentiment, but there are meaningful genre and year-to-year differences.
- Sentiment alone does **not** strongly explain popularity; popularity appears to be driven by many other factors (artist reach, production, marketing, cultural timing), with mood acting more like “flavor” than a deciding variable.

## Files Used

- `data/spotify_data clean.csv` (primary cleaned Spotify dataset)
- `data/track_data_final.csv` (supplemental track dataset used for merging duration + dates)
- `data/top500_lyrics.csv` (generated cache file to store lyrics once fetched)

## Tools / Libraries

- Data work: `pandas`, `numpy`
- Visualization: `matplotlib`, `seaborn`
- Lyrics fetching: `lyricsgenius` (Genius API)
- Sentiment: `vaderSentiment`
- Bonus modeling: `scikit-learn` (PCA, logistic regression)
