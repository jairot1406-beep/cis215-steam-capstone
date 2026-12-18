# Steam Games: Pricing, Critic Scores, and Player Recommendations

This project explores a dataset of Steam video games to examine how game pricing and genre relate to Metacritic scores and player recommendation counts. It is written for indie developers and data analytics readers who want to understand whether higher prices and certain genres earn higher ratings. 

## Analysis Question

Do paid Steam games achieve higher review scores and player recommendations than free-to-play games, and which game genres earn the highest ratings?

## Data Sources

- **Steam Games (Get Your Game On: Metacritic, Recommendations, and Price)**: Collected from the Steam API and published on Kaggle by The Devastator, accessed December 6, 2026. Available at `https://www.kaggle.com/datasets/thedevastator/get-your-game-on-metacritic-recommendations-and` (stored locally in `data/raw/games-features-edit.csv`). License: Steam API Terms of Use (public educational and research use).

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings

- **Paid vs. Free:** Free-to-play titles edge out paid games on median Metacritic score (75.0 vs. 73.0) and earn more than double the median player recommendations (821.0 vs. 403.0), most likely due to zero-cost entry and the more popular free releases receiving critic reviews.
- **Price Tiers:** Low-priced paid games (\$0.99–\$9.99) pull down the overall paid median due to high market saturation. Higher price tiers generally climb in ratings, with full-priced \$59.99 releases earning the highest medians overall (81.5 Metacritic and 9,101 player recommendations).
- **Top Genres (Critics):** Sports (76.0), Massively Multiplayer (75.0), and RPG (74.5) lead median Metacritic scores, while Simulation (71.0), Casual (72.0), and Indie (72.0) sit lowest.
- **Top Genres (Players):** Massively Multiplayer leads player recommendations by a wide margin (980.0), followed by Action (556.5) and RPG (511.0).

## Limitations and Future Work

- **Reporting Cutoff (`0` vs. `101+`):** After filtering out placeholder zeros in `player_df`, the minimum `RecommendationCount` is 101—no title has 1–100 recommendations. A `0` likely acts as a cutoff for smaller games rather than zero reviews, introducing survivorship bias that pushes median recommendation counts higher.
- **Metacritic Selection Bias:** Fewer than half of cleaned titles (2,210 of 4,794) have Metacritic scores, and only 102 free-to-play games are rated by critics, skewing the free-to-play median upward.
- **Overlapping Genres & Static Pricing:** Games can hold multiple genre flags at once (so genres are not mutually exclusive), and `PriceInitial` reflects launch pricing rather than Steam seasonal discounts or current 2026 store data.
- **Future Work:** With more time or data, future work could incorporate active player counts, playtime hours, Steam sale history, weighted primary/sub-genre tags, and a scaled user review score alongside recommendation counts.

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

- Google Gemini, Gemini 4 Hydrogen (default setting), helped me structure the repository folders, troubleshoot Git PATH commands in PowerShell, and write the READMEs along with the markdown for data quality and analysis. Used some of Gemini's code marked on the comment of the cells.
