# Spotify Dashboard

A dashboard for exploring my Spotify listening history, built with Python, SQL and Streamlit.

## What it does

- Loads Spotify listening history (JSON files) into a MySQL database
- Cleans and analyzes the data with SQL views
- Shows it in a multi-page Streamlit app with Plotly charts: top tracks and artists, retained tracks and artists, daily timeline, hourly plays, hourly top tracks and a periodic leaderboard

## Project layout

| Path | Purpose |
|---|---|
| `load_data.py` | Loads the JSON files from `Data/` into the database |
| `SQL/` | Cleaning and analytics queries |
| `🏠_Homepage.py`, `pages/` | The Streamlit app |
| `helpers.py` | Database access and artwork lookups |

## Status

I ran this with a hosted database that may no longer hold my data. The listening history is not part of this repository, so you need your own export and MySQL database. The settings are read from a `.env` file: `AIVEN_DB_URL` and `GENIUS_ACCESS_TOKEN`.
