# Data Documentation

## Source

- **Dataset:** Get Your Game On: Metacritic, Recommendations, and Price (`games-features-edit.csv`)
- **Origin:** Collected from the Steam API and published on Kaggle by The Devastator (`https://www.kaggle.com/datasets/thedevastator/get-your-game-on-metacritic-recommendations-and`), accessed December 6, 2026.
- **License:** Steam API Terms of Use (public educational and research use).

## Variables (12,624 rows, 19 columns)

- `ResponseName` (`str`): Title of the Steam listing.
- `ReleaseDate` (`str`): Release date listed on Steam (`86` missing values).
- `Metacritic` (`int64`): Critic review score (`0`–`96`; `0` indicates no Metacritic score).
- `RecommendationCount` (`int64`): Total user recommendations on Steam (`0`–`1,427,633`).
- `PriceInitial` (`float64`): Initial USD price on Steam (`$0.00`–`$449.99`).
- `IsFree` (`bool`): Whether the listing is free-to-play (`True`/`False`).
- `GenreIs...` (`bool`, 13 columns): Boolean indicators (`True`/`False`) for `NonGame`, `Indie`, `Action`, `Adventure`, `Casual`, `Strategy`, `RPG`, `Simulation`, `EarlyAccess`, `FreeToPlay`, `Sports`, `Racing`, and `MassivelyMultiplayer`.

## Known Limits

- `RecommendationCount` reporting cutoff (`0` vs. `101+`):Once `0` values are filtered out, the minimum `RecommendationCount` is `101`—no title has 1–100 recommendations, meaning `0` likely acts as a placeholder for games below a 100-recommendation cutoff rather than zero reviews.
- Overlapping genres & static pricing: Games can carry multiple `GenreIs...` flags at once (so genres are not mutually exclusive), and `PriceInitial` reflects launch pricing rather than Steam seasonal sales or discounts.
- Snapshot only captures listings available on Steam when the API data was pulled; excludes console exclusives and newer releases.
- Over 75% of rows record `0` for `Metacritic` rather than `NaN` when no critic score exists, which will pull down averages unless filtered during analysis.
- Contains **114 exact duplicate rows** and **86 missing `ReleaseDate` entries** that must be handled in the cleaning step.
- Includes non-game software entries (`GenreIsNonGame == True`) and high-priced software/bundles up to `$449.99`.

## Ethics

- All data comes from publicly available Steam Store listings and aggregated user review counts; no private user accounts, personally identifiable information (PII), or sensitive personal records are included.
- Because Steam tags can include non-game software and unreviewed titles default to `0` on Metacritic, findings should not be used to misrepresent individual developers or treat missing critic scores as poor game quality.