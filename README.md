# Steam Games: Pricing, Critic Scores, and Player Recommendations

This project explores a dataset of Steam video games to examine how game pricing and genre relate to Metacritic scores and player recommendation counts. It is written for gamers, indie developers, and data analytics readers who want to understand whether higher prices or critical acclaim actually translate into stronger player recommendations on PC.

## Analysis Question

How do Metacritic scores and user recommendation counts differ across Steam game price tiers and genres, and do higher critic scores correlate with greater player recommendations?

## Data Sources

- **Steam Games (Get Your Game On: Metacritic, Recommendations, and Price)**: Collected from the Steam API and published on Kaggle by The Devastator, accessed December 6, 2026. Available at `https://www.kaggle.com/datasets/thedevastator/get-your-game-on-metacritic-recommendations-and` (stored locally in `data/raw/games-features-edit.csv`). License: Steam API Terms of Use (public educational and research use).

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings

- *In progress — initial data exploration completed in Checkpoint 1; full findings and statistics will be added after data cleaning and charting in Part 2.*

## Limitations and Future Work

- The dataset only captures games listed on Steam at the time of the API snapshot, excluding console exclusives, non-Steam PC platforms, and newer releases, while many smaller indie games lack a Metacritic score.
- With more time or data, future work could incorporate active player counts, playtime hours, and user review sentiment to compare critical reception against long-term player engagement.

## Project Structure
```
cis215-steam-capstone/
 ├── data/
 │   ├── raw/              # Original data, never edited
 │   └── README.md         # Data sources and limits
 ├── notebooks/
 │   └── analysis.ipynb    # The full analysis
 ├── output/
 │   └── figures/          # Saved charts
 ├── requirements.txt
 └── README.md
```
## Author

Jairo Torres, December 2026. Built for CIS215 Foundations of Data Analytics at Phoenix College.

## AI Tools Used

- Google Gemini, Gemini 4 Hydrogen (default setting), helped me structure the repository folders, troubleshoot Git PATH commands in PowerShell, and write the README's along with the markdown for data quality and analysis.
