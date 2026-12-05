# Who's Right About the Box Office?

ISA 401 Final Project, Fall 2026, Team 14, Section B

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | [link] |
| Recorded technical presentation | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Seth Law | [for example: the API pulls and the merge] | [https://USERNAME.github.io/portfolio/#...] |
| Mia DeFazio | TMDB API acquisition, data cleaning, transformation and validation |  https://defazimd.github.io/portfolio/|
| Scarlett Haynes | Rotten Tomatoes web scraping, cleaning and validation | https://haynessf-png.github.io/portfolio-2/|

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

Where do critics and audiences disagree most (by studio, genre, or release year) and does that disagreement predict box-office performance?
It matters because studios and viewers only review scores but critics and audiences can often disagree. So knowing where the gap is the largest and if it can predict
box-office returns can help with marketing and release decisions. What is new is that since no existing data set explains why critics and audiences disagree, so we
had to build one that does.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| The Movie Database (TMDB) | https://developer.themoviedb.org/reference/discover-movie | API | One movie released in 2025 | markdowns/isa_project_tmdb.Rmd |
| Rotten Tomatoes | https://www.rottentomatoes.com/ | Web scraping (rvest, httr2) | One movie from the TMDB list | markdowns/rotten_tomatoes_scrape_and_clean.Rmd |
| [name] | [url] | [ ] | [ ] | [ ] |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | [ ] |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | [ ] |
| 3. Merge | `markdowns/03_merge.Rmd` | [ ] |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | [ ] |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.


## How to Reproduce

1. **R Version:** R 4.6.1
2. **Required Packages:** `tidyverse`, `httr2`, `jsonlite`, and `here`.
3. **API Authentication:** Obtain your own TMDB API Read Access Token and create a `.Renviron` file in your home directory with the following environment variable:
   - `TMDB_TOKEN=YOUR_TOKEN_HERE`
4. Restart RStudio to load the environment variable.
5. Run the TMDB acquisition R Markdown file to collect, clean, and validate the movie data.
6. The processed dataset will be exported to `data/processed/tmdb_movies.csv`.

## The Final Dataset

- File: `data/processed/[name].csv`
- One row is: [ ]
- Rows and columns: [ ]

| Column | Type | Description | Source |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |

## Data Issues and How We Handled Them
API Portion: The TMDB dataset was checked for missing values, duplicate movie IDs and zero financial values. No duplicate IDs or NA values were identified. However, three movies contained zero values for budget or revenue, which may indicate unavailable financial information. These movies were retained for further analysis because their other movie characteristics remain relevant.

Web Scraping Portion: Web Scraping Portion: The Rotten Tomatoes data was checked for missing scores, duplicate movies and movies not released in theaters. Two movies (Conjuring: The Beyond and Sidelined: The QB and Me) had no critic or audience score and were removed, leaving 218 movies. No duplicates were found. Seven streaming-only movies were kept but marked with released_in_theaters = FALSE so they can be left out of the box office analysis. Distributor names written in different ways (for example, "Walt Disney" and "Disney/Pixar") were grouped into one studio, and four movies whose Rotten Tomatoes web address could not be built from the title were entered by hand.

## Validation Table
The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
|---|---|---|



## Limitations

API Acquisition: The dataset contains 20 popular movies released between 2021 and 2025. The number of movies varies by release year, which may limit comparisons across years.

Web Scraping: Rotten Tomatoes scores change over time, so these values reflect when the data was collected (December 2026). Rotten Tomatoes Terms of Use limit automated data collection, so the data is used only for this class project.
