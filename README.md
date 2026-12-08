# Movie Critics vs. Audiences: Does Rating Disagreement Predict Box-Office Performance?

ISA 401 Final Project, Fall 2026, Team 14, Section B


## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) |(https://public.tableau.com/app/profile/mia.defazio/viz/ISA401_Group14_Final_Storyboard/MovieCriticsvs_Audiences-FinalStoryboard) |
| Recorded technical presentation | https://www.youtube.com/watch?v=mrCgLPNSYsA |
| This repository | (https://github.com/defazimd/final_project_isa_group14)|

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Seth Law | Pulled movie review summaries from Wikipedia in R and organized key details like Rotten Tomatoes percentages, CinemaScore grades, and critic-audience disagreements into spreadsheet columns. Built and validated the merged tables combining the TMDB API, Rotten Tomatoes web-scraped, and Wikipedia extraction datasets into one dataset. |https://sethl49.github.io/portfolio/|
| Mia DeFazio | Acquired movie data using the TMDB REST API in R. Cleaned, transformed, and validated movie characteristics and financial data. Developed Tableau visualizations examining movie ratings, popularity, production budgets, and box-office revenue. |https://defazimd.github.io/portfolio/#movie-analysis|
| Scarlett Haynes | Scraped, cleaned and validated Rotten Tomatoes critic and audience scores in R. Developed Tableau visualizations comparing critic and audience scores by studio, genre and release year, a summary table of the biggest and smallest score gaps, and a chart of box-office return by whether critics or audiences liked a movie more. | https://haynessf-png.github.io/portfolio-2/|

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

Where do critics and audiences disagree most by studio, genre, or release year, and does that disagreement predict box-office performance?

Understanding the differences between critic and audience opinions can help movie studios make more informed marketing, production, and release decisions. Our project combines movie characteristics, financial performance, critic ratings, audience ratings, and reception text to investigate these relationships.
The novelty of our project comes from building a custom dataset using multiple real-world data sources rather than relying on an existing dataset.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| The Movie Database (TMDB) | https://developer.themoviedb.org/ | API | One movie released between 2015 and 2025 | markdowns/isa_project_tmdb.Rmd |
| Rotten Tomatoes | https://www.rottentomatoes.com/ | Web scraping | One movie from the TMDB list | markdowns/rotten_tomatoes_scrape_and_clean.Rmd |
| Wikipedia | https://www.wikipedia.org/ | Text extraction | Movie reception information | markdowns/01c_wiki_extraction_github.Rmd |


## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. TMDB (API) | markdowns/isa_project_tmdb.Rmd | Pulls 220 movies (20 per year, 2015–2025) from the TMDB API and saves `data/processed/tmdb_movies.csv`. |
| 2. Rotten Tomatoes (web scraping) | markdowns/rotten_tomatoes_scrape_and_clean.Rmd | Scrapes critic and audience scores for the same 220 movies and saves `data/processed/rotten_tomatoes_scrape.csv` (218 movies with both scores). |
| 3. Wikipedia (API) | markdowns/01c_wiki_extraction_github.Rmd | Pulls each movie's Wikipedia "Reception" section and extracts scores like CinemaScore and Metacritic. |
| 4. Merge | markdowns/merged_datasets.Rmd | Joins the three sources by TMDB ID, adds profit, ROI and score gaps, and saves `data/processed/final_merged_dataset.csv'. |
| 5. Validate and summarize | markdowns/04_validate.Rmd | Checks for duplicates, missing IDs, out-of-range scores and failed matches, and makes summary tables. |
| 6. Summary table | markdowns/disagreement_summary_table.Rmd | Finds the biggest and smallest average score gaps by genre, release year and studio, and saves `data/processed/disagreement_summary_table.csv` for the dashboard table. |


## How to Reproduce

1. **R Version:** R 4.6.1
2. **Required Packages:** `tidyverse`, `httr2`, `jsonlite`, `here`, and `rvest`.
3. Clone the team GitHub repository and open `project.Rproj` in RStudio.
4. Create a local `.Renviron` file containing the required API credentials:
   - `TMDB_TOKEN=YOUR_TOKEN_HERE`
5. Restart RStudio to load the environment variables.
6. Run `isa_project_tmdb.Rmd` to acquire TMDB movie data.
7. Run `rotten_tomatoes_scrape_and_clean.Rmd` to collect and clean critic and audience ratings.
8. Run `01c_wiki_extraction_github.Rmd` to retrieve and process Wikipedia reception information.
9. Run `merged_datasets.Rmd` to create the final integrated dataset.
10. Run `04_validate.Rmd` to validate the final dataset and generate descriptive summaries.
11. (Optional) Run `disagreement_summary_table.Rmd` to create `disagreement_summary_table.csv`, the summary table of the biggest and smallest score gaps shown in the dashboard and presentation.
12. Connect the final processed CSV to Tableau to reproduce the visual analysis.

## The Final Dataset

- File: `data/processed/final_merged_dataset.csv`
- One row is: One unique movie released between 2015 and 2025.
- Rows and columns: 220 rows (one row per movie) and 37 columns.

| Column | Type | Description | Source |
|---|---|---|---|
| Movie ID | Integer | Unique movie identifier | TMDB |
| Title | Character | Movie title | TMDB |
| Release Year | Integer | Year the movie was released | TMDB |
| Genre | Character | Movie genre classification | TMDB |
| Production Company | Character | Company responsible for movie production | TMDB |
| Budget | Numeric | Movie production budget | TMDB |
| Revenue | Numeric | Reported movie revenue | TMDB |
| Popularity | Numeric | TMDB popularity metric | TMDB |
| TMDB Rating | Numeric | Average TMDB user rating | TMDB |
| Critic Score | Numeric | Rotten Tomatoes critic approval score | Rotten Tomatoes |
| Audience Score | Numeric | Rotten Tomatoes audience score | Rotten Tomatoes |
| Rating Gap | Numeric | Audience score minus critic score | Calculated |
| Absolute Rating Gap | Numeric | Magnitude of critic-audience disagreement | Calculated |

## Data Issues and How We Handled Them
API Portion: The TMDB dataset was checked for missing values, duplicate movie IDs and zero financial values. No duplicate IDs or NA values were identified. However, three movies contained zero values for budget or revenue, which may indicate unavailable financial information. These movies were retained for further analysis because their other movie characteristics remain relevant.

Web Scraping Portion: The Rotten Tomatoes data was checked for missing scores, duplicate movies and movies not released in theaters. Two movies (Conjuring: The Beyond and Sidelined: The QB and Me) had no critic or audience score and were removed, leaving 218 movies. No duplicates were found. Seven streaming-only movies were kept but marked with released_in_theaters = FALSE so they can be left out of the box office analysis. Distributor names written in different ways (for example, "Walt Disney" and "Disney/Pixar") were grouped into one studio, and four movies whose Rotten Tomatoes web address could not be built from the title were entered by hand.

**Wikipedia Portion:** Wikipedia reception text was retrieved for 217 of the 220 movies, resulting in a retrieval rate of 98.64%. Three movies did not have an available reception section. During preliminary validation, some Wikipedia search results were found to correspond to incorrect movies or alternate versions. These matches will be reviewed before LLM extraction and final data integration.

**Data Integration:** Movie identifiers and release years will be standardized across the datasets to prevent incorrect matches. Missing observations and failed joins will be documented during final validation.

## Validation Table
The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
| Rule | Rows that break it | What we did |
|---|---|---|
| Duplicate movie IDs | 0 | None found. |
| Missing movie IDs | 0 | None found. |
| Missing release years | 0 | None found. |
| Invalid release years | 0 | None found. |
| Invalid critic scores | 0 | None found. |
| Invalid audience scores | 0 | None found. |
| Invalid TMDB ratings | 0 | None found. |
| Negative budgets | 0 | None found. |
| Negative revenue | 0 | None found. |
| Missing critic scores | 2 | Conjuring: The Beyond and Sidelined: The QB and Me have no Rotten Tomatoes scores. Kept, but left out of the score charts. |
| Missing audience scores | 2 | The same two movies. |
| Zero or missing budgets | 4 | Kept; profit and ROI left blank. |
| Zero or missing revenue | 8 | Kept; profit and ROI left blank. Most are streaming releases. |
| Unmatched Rotten Tomatoes records | 2 | The same two movies with no scores. |
| Unmatched Wikipedia records | 74 | Kept with blank Wikipedia columns. |



## Limitations

Movie Selection: The project focuses on a selected sample of movies released between 2015 and 2025, which may not represent the entire film industry.

Financial Data: Some movies have missing or zero budget and revenue values, limiting financial performance comparisons.

Rating Data: Rotten Tomatoes ratings change over time, so the collected scores represent a snapshot of audience and critic opinions. Rotten Tomatoes' robots.txt allows its movie pages to be crawled, but its Terms of Use do not allow scraping. We only scraped the 220 movies we needed, waited 1 second between requests, and used the data only for this class project.

Wikipedia Data: Some movies lack reception sections, and automated searches may retrieve incorrect movie pages.

Box-Office Performance: Factors beyond critic and audience ratings, including marketing budgets, release timing, and franchise popularity, may influence revenue.
