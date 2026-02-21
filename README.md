# Spotify 2023 Streaming Analytics
SQL-Based Data Analysis of Global Music Trends

## Project Objective
This project analyzes the Most Streamed Spotify Songs of 2023 dataset using SQL to uncover:
* Artist market concentration
* Factors influencing stream counts
* Release-year performance trends
* Playlist impact on popularity
* Relationships between audio features and streaming success

The goal is to apply structured query techniques to generate actionable insights similar to those used in music streaming business intelligence teams.

## Dataset Overview
The dataset contains information about the most-streamed tracks on Spotify in 2023, including:
* Artist name
* Track name
* Release year
* Total streams
* BPM (tempo)
* Energy
* Danceability
* Acousticness
* Speechiness
* Playlist counts (Spotify and Apple Music)

Source: Kaggle (Spotify 2023 dataset)
Imported into MySQL for relational querying.

## Database Structure
The project includes:
* spotify-2023.csv - Raw dataset
* Schema.sql - Table schema definition
* spotify_2023_spotify_data.sql - Data load script
* SQL_queries.sql - All analysis queries

Data was imported into MySQL using LOAD DATA INFILE.

## Business Questions Addressed
1. Market Concentration
   * Which artists control the largest share of total streams?
   * What percentage of total streams is dominated by the top 10 artists?

2. Release Trends
   * How are streams distributed across release years?
   * Are newer songs outperforming older tracks?

3. Playlist Influence
   * Do songs included in more playlists generate significantly higher streams?
   * Cross-platform comparison: Spotify vs Apple Music playlist impact.

4. Audio Features and Popularity
   * Do high-tempo songs (BPM greater than 150) receive more streams?
   * Is high energy associated with higher popularity?
   * Do acoustic or speech-heavy tracks perform differently?

5. Top Performing Tracks
   * Ranking songs by total streams
   * Identifying breakout tracks of 2023

## Advanced SQL Techniques Used
* GROUP BY aggregations
* Window functions (RANK(), DENSE_RANK())
* Common Table Expressions (CTEs)
* Subqueries
* Conditional logic using CASE
* Percentage share calculations
* Filtering with analytical thresholds

## Key Insights
* A small group of artists accounts for a disproportionately large share of total streams, indicating high market concentration.
* Songs included in more playlists tend to generate significantly higher total streams.
* Recent releases (post-2015) dominate streaming totals, reflecting shifting consumption patterns toward newer music.
* High-energy tracks generally outperform highly acoustic tracks in total stream count.
* Tempo alone does not guarantee higher popularity; engagement metrics such as playlist inclusion appear more influential.

## How to Run This Project
1. Create the database and table using Schema.sql.
2. Import the dataset using:
```sql
LOAD DATA INFILE 'spotify-2023.csv'
INTO TABLE spotify_data
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

(Add LOCAL if required by your MySQL configuration.)
```
3. Run queries from SQL_queries.sql to reproduce results.

## Skills Demonstrated
* SQL data aggregation and transformation
* Business-oriented analytical thinking
* Relational database querying
* Market concentration analysis
* Feature-based performance evaluation

## Project Value
This project demonstrates the ability to use SQL not just for data retrieval, but for generating structured insights that simulate real-world streaming platform analytics.