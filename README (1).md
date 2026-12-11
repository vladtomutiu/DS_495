# Expected vs. Actual: Evaluating Shot-Based Performance in the 2025 PacWest Conference

**Vlad Tomutiu**\
DS-495 Data Science Directed Research\
Chaminade University of Honolulu\
Fall 2026

Advisor: Dr. Amber Camp

**Summary.** I asked how closely shot-based expected results (xResults) match the 2025 PacWest men's soccer standings, and which teams most outperformed or underperformed their expected performance based on their shots. Using shots, shots on target, and goals from 13 teams' conference games, I built a simple xG measure and ran 10,000 Poisson simulations of the season. xG tracks the general shape of the table (ρ = 0.90 with actual points), but a single season carries a lot of randomness, and xPoints did not clearly beat the standings when trying to predict how the 2026 season played out.

------------------------------------------------------------------------

## Research Question(s)

**Primary:** How closely do shot‑based expected results (xResults) align with the actual PacWest 2025 conference standings, and which teams show the largest discrepancies between expected and actual performance? 

**Secondary:**

1.  How well does shot-based xG predict individual match outcomes (win/draw/loss)?
2.  Do 2025 xPoints predict 2026 points better than 2025 actual points do?

**Why it matters:** Standings can hide how well a team actually played, since a few lucky or unlucky results can swing a season, especially when the conference season is only 10 games. Coaches, fans, and analysts can use expected results to flag which teams were truly strong and which may have gotten lucky, including who deserved a playoff spot.

------------------------------------------------------------------------

## Data

| Item | Details |
|------------------------------------|------------------------------------|
| **Source** | Pacific West Conference, 2025 men's soccer overall statistics: <https://thepacwest.com/stats.aspx?path=msoc&year=2026> (team stats pages). 2026 standings, used for the forecast check: <https://thepacwest.com/standings.aspx?path=msoc> |
| **Years / coverage** | 2025 season, 13 PacWest men's soccer teams, conference games only (2026 standings used only for the forecast check) |
| **Unit of observation** | `team_games.csv`: one team in one game . `games.csv`: one conference match. |
| **Sample size** | 13 teams; 65 conference matches (130 team-game rows) |
| **Outcome** | Goals scored and match result (win/draw/loss); season points and league position |
| **Predictors** | Shots on target and other shots (shots off target or blocked) |

**Cleaning and filtering:**

-   Removed non-conference and tournament games so every team is compared on the same schedule.
-   Dropped statistics not used by the model (yellow/red cards, corner kicks).
-   Stacked the 13 team tabs into one table with `01_clean.R`, saved as `data/team_games.csv`, and built a one-row-per-match file, `data/games.csv`.

### Data Availability

**Included:** The cleaned data are in `data/` (`team_games.csv`, `games.csv`). These statistics are all public and can be found on the PacWest website.

------------------------------------------------------------------------

## Methods

**Approach:** I built a simple shot-based xG measure, converted it to expected match results and expected points, and compared those against what actually happened.

| Model / technique | What it answered | Outcome | Predictors / features | How it was evaluated |
|---------------|---------------|---------------|---------------|---------------|
| Shot-based xG: xG = 0.246 × shots on target + 0.07 × other shots | Primary RQ | Goals scored | Shots on target, other shots | Goals vs. xG by team (season totals) and by game |
| xResults (xG difference ±0.5 → W/D/L) | Secondary RQ 1 | Match result | xG for and against | Confusion matrix and accuracy against actual results |
| Poisson Monte Carlo simulation (10,000 seasons) | Primary RQ | Season points and league position | Each game's xG for each side | Expected points (xPoints), 90% ranges, position probabilities, heat map |
| Rank correlation (Spearman ρ) | Secondary RQ 2 | 2026 points | 2025 xPoints vs. 2025 actual points | Correlation with 2026 points (n = 10 returning teams) |

**Key decisions:**

-   **Weights:** The weights (0.246 and 0.07) were fitted so that league-wide xG equals league-wide goals in 2025.
-   **Draw margin:** A match is an expected win when one side's xG exceeds the other's by more than 0.5 (roughly a one-goal difference after rounding); smaller gaps are expected draws.
-   **Tiebreakers:** Standings use points, then goal difference, then goals for. Ties in simulations are broken at random.
-   **Seed:** The simulation uses `set.seed(1)` so results are reproducible.

------------------------------------------------------------------------

## Results

-   **Most teams sit near their shot quality.** Season goals line up with estimated xG for most teams. Point Loma is the clear outlier (about 34 goals from roughly 24 xG), and Jessup is the opposite (about 7 goals from 13 xG).
-   **Over and underperformers.** Point Loma (27 real points vs. 19.9 expected) and Vanguard (23 vs. 17.3) earned far more points than their shots suggest. Jessup (1 vs. 8.0) and Westmont (7 vs. 12.5) earned far fewer. Smaller overperformers: Hawaiʻi Hilo (+3.1), Chaminade (+2.7), Fresno Pacific (+2.3), Menlo (+1.6).
-   **Match level is weaker than season level.** xResults picked the correct result in 36 of 65 matches (55.4%). When the model picked a winner, it was right 33 of 38 times (87%), but it called many matches draws that were not (22 predicted vs. 8 actual), which is where most accuracy is lost.
-   **The exact table is hard to reproduce.** Across 10,000 simulated seasons, a typical season put only 1 or 2 teams in their real spot (average 1.87), and the most likely finish for any team rarely had a high probability. Chaminade finished 11th but was about 61% likely to finish 13th; Westmont finished 12th, a roughly 7% outcome.
-   **Playoff stakes.** xPoints gave Concordia Irvine the last playoff spot, but Fresno Pacific took it in 2025.
-   **Forecasting 2026.** xPoints and actual points rank 2025 teams almost identically (ρ = 0.90, n = 13), but that compares two measures of the same season. For predicting 2026 points (n = 10), 2025 xPoints scored ρ = 0.30 and 2025 actual points ρ = 0.25, a gap too small to call.

**Poster:** <https://github.com/vladtomutiu/DS_495/blob/main/DS-495%20Poster.pdf>

------------------------------------------------------------------------

## Limitations

**What this analysis can't tell you:** The xG measure is not able to look at shot distance, placement, and game context, so over and underperformance will not always be accurate as it can also reflect luck, finishing skill, or shot quality that we cannot predict. The weights were fit to one season (2025) and have not been tested on others. Only 13 teams and 65 matches are included, and the 2026 comparison uses only 10 teams, so conclusions about prediction are suggestive, not conclusive. Roster turnover between seasons also weakens any forecast.

**Don't use it for:** Judging individual players or coaches, or making decisions about specific teams or recruits. It is also not a reliable way to predict single matches.

------------------------------------------------------------------------

## Repository Structure

```         
├── README.md
├── data/
│   ├── Pacwest data.xlsx   # raw team stats workbook
│   ├── team_games.csv      # cleaned: one row per team per game
│   └── games.csv           # cleaned: one row per conference match
├── 01_clean.R              # stacks the 13 team tabs, saves data/team_games.csv
├── 02_EDA_ac.qmd           # xG, xResults, simulation, and figures
├── cleaning.qmd            # earlier cleaning notebook
├── EDA.qmd                 # earlier exploration notebook
├── games.csv               # match-level data (also in data/)
├── goals_vs_xg.png         # figures produced by the analysis
├── heat_map.png
├── actual_table.png
├── expected_table.png
├── forecast_check.png
├── DS-495 Poster.pdf       # final poster
├── DS-495.Rproj            # RStudio project file
└── .gitignore├── README.md
├── data/
│   ├── Pacwest data.xlsx   # raw team stats workbook
│   ├── team_games.csv      # cleaned: one row per team per game
│   └── games.csv           # cleaned: one row per conference match
├── 01_clean.R              # stacks the 13 team tabs, saves data/team_games.csv
├── 02_EDA_ac.qmd           # xG, xResults, simulation, and figures
├── cleaning.qmd            # earlier cleaning notebook
├── EDA.qmd                 # earlier exploration notebook
├── games.csv               # match-level data (also in data/)
├── goals_vs_xg.png         # figures produced by the analysis
├── heat_map.png
├── actual_table.png
├── expected_table.png
├── forecast_check.png
├── DS-495 Poster.pdf       # final poster
├── DS-495.Rproj            # RStudio project file
└── .gitignore
```

## How to Reproduce

1.  **Software:** R with `tidyverse` (which includes `dplyr` and `ggplot2`), and Quarto to render the `.qmd`.
2.  **Get the data:** The cleaned files are in `data/`. To rebuild them, run `01_clean.R`, which reads the Google Sheet of team stats.
3.  **Run in order:** `01_clean.R` → `02_EDA_ac.qmd`
4.  **Outputs:** An HTML report (`02_EDA_ac.html`) and the figures `goals_vs_xg.png`, `heat_map.png`, `actual_table.png`, and `expected_table.png`.

------------------------------------------------------------------------

## Next Steps

-   Add the 2023 and 2024 seasons, fit the weights on two seasons, and test on the third.
-   Compare against simple baselines (home team wins, team with more shots wins).
-   Account for home/away, travel over the Pacific, and opponent strength.
-   Try other draw cutoffs (0.25, 0.75) or use Poisson win/draw/loss probabilities instead of a hard cutoff.
-   Test with more seasons whether first-half xG predicts second-half points better than first-half goal difference.

## Acknowledgments

Thank you to Dr. Amber Camp for guidance on this project. Statistics come from the Pacific West Conference. Presented at the Data Science Directed Research Symposium, Chaminade University of Honolulu, December 2, 2026.

## Project Summary for Resume

> Built a shot-based expected goals (xG) model in R and ran 10,000 Poisson Monte Carlo season simulations on 2025 PacWest men's soccer data (13 teams, 65 matches) to identify over and underperforming teams and test whether xPoints predict future results; presented at the Chaminade DS-495 Symposium.

## Contact

Vlad Tomutiu · [vlad.tomutiu\@gmail.com](vlad.tomutiu@gmail.com){.email} · <https://github.com/vladtomutiu>
