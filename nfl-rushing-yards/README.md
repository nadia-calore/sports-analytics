# NFL Rushing Yards — 2026

Predicting final-season rushing yards from Weeks 1–2, with weekly tracking for five running backs: Kenneth Walker III, Derrick Henry, Jahmyr Gibbs, Jonathan Taylor, and Bijan Robinson.

## Files

- `NFL_Total_Rushing_Yards.ipynb` — The model and the weekly projections.
- `NFL_RB_2026_Weekly_Tracking.xlsx` — Weekly rushing yards, cumulative totals, games played, and pace, updated each week.
- `Rushing_Yards_Total_2015_2025.xlsx` — Training data, 2015–2025 seasons.
- `rb_training_pool.csv` — Cleaned training pool (194 player-seasons, 2016–2025) rebuilt by the notebook each run; not needed to run the notebook.

## Method

- Linear regression: final-season yards predicted from Weeks 1–2 yards.
- Intercept 279.988, coefficient 4.6643 on Weeks 1–2 yards.
- Leave-one-group-out cross-validation R² 0.321; naive R² 0.335; correlation between Weeks 1–2 yards and final yards 0.580.
- The residual standard deviation is computed from the model residuals, not hard-coded: 357.94 yards, giving a 90% range of ±587.02 yards (1.64 × SD).
- In the weekly tracker, a week a back did not play is marked BYE, not 0 — a real 0 counts as a played game.

## Status after Week 13

- Gibbs: 1,337 yards in 12 games, on pace for 1,894.1 — already past his 1,250.2 model projection. He needs 153.6 yards per game over his last 5 games to reach the 2,105-yard record.
- Walker: 932 yards in 9 games. He missed 3 games to injury, so he can play at most 14 of 17 — at his current per-game rate that projects to about 1,450. Henry: 876 in 12, pace 1,241.0. Taylor: 893 in 12, pace 1,265.1. Robinson: 1,120 in 12, pace 1,586.7.

Keep the notebook in the same folder as the data files — it loads them by filename.
