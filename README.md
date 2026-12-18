# Movie Data Analysis

Exploratory data analysis of a dataset of 9,827 movies, covering genres, ratings, popularity and release years. Built with Python, pandas and seaborn.

## Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Tools and skills](#tools-and-skills)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [Questions and answers](#questions-and-answers)
- [Key takeaways](#key-takeaways)
- [Challenges and fixes](#challenges-and-fixes)
- [Limitations](#limitations)
- [Future work](#future-work)
- [How to run](#how-to-run)
- [Data source and acknowledgements](#data-source-and-acknowledgements)

## Overview

This project takes a raw movie dataset, cleans it, reshapes it so every movie can be analysed by genre, and answers five questions with tables and charts. The full code, the outputs and a written report are included in this repository.

## Objectives

- Clean and prepare a real-world dataset for analysis
- Turn a multi-value text column (genres) into an analysable format
- Group a numeric rating into meaningful bands
- Answer questions about genres, popularity, ratings and release years
- Present the results with clear visualisations and honest limitations

## Dataset

The dataset has **9,827 movies** and **9 columns**, with no missing values and no duplicate rows.

| Column | Description |
|---|---|
| `Release_Date` | Release date of the movie |
| `Title` | Movie title |
| `Overview` | Short plot summary |
| `Popularity` | Popularity score (strongly right-skewed: median 21.2, maximum 5,083.95) |
| `Vote_Count` | Number of votes (mean about 1,393, maximum 31,077) |
| `Vote_Average` | Average rating from 0 to 10 (mean 6.44) |
| `Original_Language` | Language code |
| `Genre` | Comma-separated genres, such as `Action, Adventure, Science Fiction` |
| `Poster_Url` | Link to the poster image |

## Tools and skills

**Tools:** Python, pandas, NumPy, Matplotlib, seaborn, Jupyter Notebook

**Skills practised:**

- Data cleaning: null and duplicate checks, date conversion, dropping unneeded columns
- Feature engineering: year extraction, quartile-based rating bands, a unique movie ID
- Data reshaping: splitting text into lists and exploding to one genre per row
- Exploratory analysis: summary statistics, outlier spotting, ranking, handling ties
- Data visualisation: bar charts and histograms with labelled axes
- Debugging: reading tracebacks and avoiding errors when notebook cells are re-run

## Project structure

```
.
├── README.md
├── movie-data-analysis.ipynb               # Jupyter notebook 					with the full analysis
├── analysis_code.pdf                  # PDF export of the notebook (code and outputs)
├── Movie Data Analysis Report.docx    # written report
├── moviedb.csv                        # dataset
├── requirements.txt                   # Python libraries
└── png/                               # chart images used in this README
```

## Methodology

1. **Load and inspect.** Read the CSV, then check the shape, data types, missing values, duplicates and summary statistics.
2. **Convert dates.** Turned `Release_Date` into a date type, then kept only the year.
3. **Drop columns.** Removed `Overview`, `Original_Language` and `Poster_Url`, which do not help with this analysis.
4. **Create rating bands.** Split `Vote_Average` at its quartiles (5.9, 6.5 and 7.1) into four bands: `not_popular`, `below_avg`, `average` and `popular`. The lowest value is included so movies rated 0 are kept.
5. **Add an ID and keep a movie-level copy.** Gave every movie a unique `Movie_ID` and saved a one-row-per-movie copy before splitting genres.
6. **Split genres.** Split the `Genre` text into lists and exploded it, so each movie has one row per genre. The data grew from 9,827 rows to 25,793 rows with 19 distinct genres.
7. **Analyse and visualise.** Answered each question with counts, rankings and charts.

Key code from the cleaning steps:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load the data (lineterminator matches the line endings in this file)
df = pd.read_csv('moviedb.csv', lineterminator='\n')

# Convert the text dates to datetime, then keep only the year
df['Release_Date'] = pd.to_datetime(df['Release_Date'])
df['Release_Date'] = df['Release_Date'].dt.year

# Drop columns that do not help this analysis
df.drop(['Overview', 'Original_Language', 'Poster_Url'], axis=1, inplace=True)

# Keep the numeric rating before it is replaced by text bands
df['Vote_Avg_Num'] = df['Vote_Average']

def categorise_col(df, col, labels):
    """Bin a numeric column into quartile-based categories."""
    stats = df[col].describe()
    edges = [stats['min'], stats['25%'], stats['50%'], stats['75%'], stats['max']]
    # include_lowest=True keeps the minimum value, so movies rated 0 are not lost
    df[col] = pd.cut(df[col], edges, labels=labels,
                     duplicates='drop', include_lowest=True)
    return df

labels = ['not_popular', 'below_avg', 'average', 'popular']
df = categorise_col(df, 'Vote_Average', labels)

# Unique ID per movie, plus a one-row-per-movie copy for movie-level questions
df['Movie_ID'] = np.arange(len(df))
df_movies = df.copy()

# One row per genre: split the text into lists, then explode
df['Genre'] = df['Genre'].str.split(', ')
df = df.explode('Genre').reset_index(drop=True)
df['Genre'] = df['Genre'].astype('category')
```

## Questions and answers

### Q1. What is the most frequent genre in the dataset?

**Drama.** It is tagged on **38.1% of all movies** and accounts for 3,744 of the 25,793 genre tags (about 14.5%).

| Genre | Share of movies |
|---|---|
| Drama | 38.1% |
| Comedy | 30.8% |
| Action | 27.3% |
| Thriller | 25.3% |
| Adventure | 18.9% |
| Romance | 15.0% |
| Horror | 15.0% |
| Animation | 14.6% |
| Family | 14.4% |
| Fantasy | 13.3% |

The rarest genres are Western (1.4%), TV Movie (2.2%) and Documentary (2.2%). The shares add up to more than 100% because one movie can carry several genres.

![Share of movies per genre](png/genre_share.png)

### Q2. How are movies distributed across the rating bands?

The four bands are almost equal in size because they were cut at the quartiles of `Vote_Average`.

| Band | Rating range | Movies |
|---|---|---|
| `not_popular` | 0 to 5.9 | 2,567 |
| `below_avg` | above 5.9 to 6.5 | 2,398 |
| `average` | above 6.5 to 7.1 | 2,412 |
| `popular` | above 7.1 to 10 | 2,450 |

Using `include_lowest=True` keeps 100 movies rated 0 inside `not_popular`. Without it, those movies became missing values and were dropped.

![Distribution of rating bands](png/rating_bands.png)

### Q3. Which movie has the highest popularity, and what are its genres?

**Spider-Man: No Way Home** (2021), with a popularity score of **5,083.954** and 8,940 votes. Its genres are Action, Adventure and Science Fiction.

The next four are *The Batman* (3,827.658), *No Exit* (2,618.087), *Encanto* (2,402.201) and *The King's Man* (1,895.511).

### Q4. Which movies have the lowest popularity, and what are their genres?

**Two movies tie** at a popularity of **13.354**:

| Movie | Year | Votes | Genres |
|---|---|---|---|
| The United States vs. Billie Holiday | 2021 | 152 | Music, Drama, History |
| Threads | 1984 | 186 | War, Drama, Science Fiction |

### Q5. How has the number of movies changed over time?

The number of movies rises steeply after 1980, and the most recent period has by far the most releases. Movies before 1960 are very sparse.

![Release year distribution](png/release_year_histogram.png)

*Note: the histogram is built from the genre-split data, so a movie with three genres is counted three times. The trend is clear, but exact counts per year should come from the one-row-per-movie copy.*

## Key takeaways

- **Splitting a multi-value column changes your counts.** After the genre split, each movie appears once per genre. Keep a one-row-per-movie copy for movie-level questions.
- **Check the data right after loading it.** A quick look at the shape and data types catches a failed parse before it causes confusing errors later.
- **Run cells that change data only once.** Re-running a cell that drops columns or converts a type causes errors. Use *Restart and Run All* to confirm the notebook works from top to bottom.
- **Small options matter.** One argument (`include_lowest=True`) decided whether 100 movies stayed in the analysis.
- **Rating bands are relative.** They describe a movie compared with the others in this dataset, not an absolute quality score.

## Challenges and fixes

| Problem | Cause | Fix |
|---|---|---|
| `KeyError` when dropping columns | The cell had already run once, so the columns were gone | Restart and run all cells in order |
| File loaded as 0 rows and thousands of columns | A line-ending setting that did not match the file | Match the `lineterminator` argument to the file, or re-download the CSV |
| Movies rated 0 disappeared | `pd.cut` excludes the lowest edge by default | Add `include_lowest=True` |
| Inflated counts after the genre split | One row per movie and genre | Use a movie-level copy for movie questions |

## Limitations

- Rating bands are based on this dataset's quartiles, so they are relative.
- Ratings from movies with few votes are less reliable. A minimum vote count would give fairer comparisons.
- Popularity is heavily skewed by a few very popular movies, so the mean is misleading and the median is a better summary.
- The poster links point to TMDB, so this is a general movie dataset and not a streaming catalogue.

## Future work

- Compare average rating by genre, using only movies with a minimum number of votes
- Show how genre popularity changes by decade
- Find which genres appear together most often
- Add a weighted rating that adjusts for low vote counts
- Repeat the analysis in SQL and compare the results with pandas

## How to run

1. Clone the repository and open its folder.
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Jupyter from the same folder as `moviedb.csv`:
   ```bash
   jupyter notebook
   ```
4. Open `movie-data-analysis.ipynb` and run all cells in order with **Kernel → Restart & Run All**. If you cannot run notebooks, `analysis_code.pdf` shows the same code with its outputs.

If loading gives a table with 0 rows and thousands of columns, the line-ending setting does not match your copy of the file. Remove the `lineterminator` argument, or set it to `'\r'`, and check that `df.shape` is `(9827, 9)`.


