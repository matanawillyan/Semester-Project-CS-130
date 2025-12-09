# Methodology

## Data Sources
- The dataset used in this project is **spotify_christmas_streams_kworb_2017_2025.csv** from **Kaggle.com**
- The original source for this dataset is **Kworb.net**, which compiles Spotify daily global streaming numbers.
- The dataset covers **daily streams from 2017 to 2025** for multiple popular Christmas songs.

---

## Data Preparation / Cleaning
- Converted the file into a serie of string, then into a list as asked in past labs.
- Converted the `date` column from string format to a pandas `datetime` object for proper time-based analysis.
- Created new columns derived from the date:
  - `year` (ex: 2020)
  - `month` (ex: 12 for December)
  - `day_of_week` (ex: Monday, Tuesday…)
- Converted all stream counts to **millions** when plotting, making the results easier to interpret.
- Grouped data by:
  - `track` to calculate total streams for each song.
  - `year` and `month` to calculate December totals.
  - `year` for year-to-year seasonal comparisons.
- Fixed formatting for visualizations to avoid scientific notation by dividing numbers by 1,000,000.
- Ensured that duplicated rows or repeated days were grouped correctly so the totals would be accurate.

---

## Assumptions
- December was assumed to represent the **Christmas listening season**, so most seasonal analysis focuses on December only.
- Streams were counted as they appear in the dataset, assuming that Kworb’s daily totals are accurate and complete.
- Songs included in the dataset were assumed to be representative of popular Christmas music trends on Spotify.
- Missing intermediate days in the dataset were assumed unavailable reporting.
- All streams were assumed to be global daily streams, not country-specific.

---

## Limitations
- The dataset does **not** include every Christmas song on Spotify — only the tracks provided in the CSV.
- Some songs appear inconsistently across years, which may affect growth trend analysis.
- Release date information for each track is not included, limiting “classic vs. modern” comparisons.
- The dataset does not distinguish between versions (live, remastered, acoustic), which may combine streams unintentionally.
- Spotify user growth over time naturally increases streams, which can inflate year-to-year comparisons.
- External factors such as TikTok trends, movies, or viral moments are not represented in the data but may influence spikes.
- Still didn't have the experience working with coding in Phyton with this type of project that affected in the development and final result of project.

