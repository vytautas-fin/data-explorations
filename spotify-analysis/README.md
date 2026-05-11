# Spotify Top 50 - 2020 Chart Analysis

EDA on the 50 most streamed Spotify tracks of 2020, exploring what audio features and patterns define a hit song.

> **Key finding:** Pop and Hip-Hop/Rap dominated the charts (54% combined), and the data reveals a clear sonic profile of a 2020 hit - high danceability (mean: 0.72), loud (mean: -6.23 dB), and concise, with tracks clustering tightly around the 3–4 minute mark.

---

## Dataset

- **Source:** [Spotify Top 50 - 2020 (Kaggle)](https://www.kaggle.com/datasets/atillacolak/top-50-spotify-tracks-2020/data)
- **Size:** 50 tracks, 15 columns
- **Key columns:** `artist`, `track_name`, `genre`, `danceability`, `energy`, `loudness`, `tempo`, `valence`, `acousticness`

---

## Goals

- Which artists and albums dominated the 2020 charts?
- What genres defined the year, and how diverse was the landscape?
- What audio features (danceability, energy, loudness) characterise a hit?
- How do audio features correlate with each other?

---

## Key Findings

- **Artist concentration:** Just 3 artists - Billie Eilish, Travis Scott, and Dua Lipa - each placed 3 tracks, accounting for 18% of the entire chart
- **Genre dominance:** Pop (14 tracks) and Hip-Hop/Rap (13 tracks) combined for 54% of the Top 50, spread across 16 distinct genres total
- **Danceability:** 64% of tracks scored above 0.7 - rhythm and groove were non-negotiable in 2020 hits
- **Energy–loudness link:** Energy was strongly correlated with loudness and negatively correlated with acousticness, forming a coherent "loud and energetic" cluster that defined the dominant sound of the year

---

## What's Inside the Notebook

- **Data loading & inspection** - shape, dtypes, nulls, duplicates
- **Cleaning** - dtype optimisation, whitespace normalisation, sanity checks
- **EDA** - genre distribution, artist/album frequency, audio feature distributions, correlation analysis
- **Findings & limitations** - conclusions with supporting metrics and notes on dataset constraints

---

## Repo Structure

```
spotify-analysis/
├── data/                            # raw and cleaned datasets
├── spotify-analysis.ipynb           # main .ipynb file
└── README.md
```

---

## Stack

Python, Pandas, Matplotlib, Seaborn, Plotly
