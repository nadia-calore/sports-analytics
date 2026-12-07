# F1 2026 — Title Odds

Monte Carlo simulations of a constructed 2026 Formula 1 season (23 races, 6 drivers, 4 teams), based on a weekly points tracker.

## Notebooks

- `F1_2026_Championship_Weekly_Tracker.ipynb` — Drivers' championship odds. This was the first Monte Carlo simulation in the project, built to see Antonelli's odds of winning the title.
- `F1_2026_Constructors_Championship_Weekly_Tracker.ipynb` — Constructors' championship odds.
- `F1_2026_Runner_Up_Odds_Weekly_Tracker.ipynb` — Odds of finishing 2nd in the drivers' championship (P2).

## Final standings after Race 23 (Abu Dhabi GP) — season complete

- Drivers: Antonelli 442, Verstappen 341, Russell 294, Norris 284, Hamilton 283, Leclerc 262. Antonelli is champion by 101 points; Verstappen is runner-up by 47 points.
- Constructors: Mercedes 736, Ferrari 545, Red Bull 485, McLaren 484. Mercedes are champions by 191 points; Red Bull take P3 by 1 point over McLaren.
- No races remain, so the notebooks now return the final standings rather than simulating.

## Method

- Each simulation drew a driver's or team's points for each remaining race from their actual race results so far, and repeated that 1,000,000 times (100,000 for the championship notebook).
- The random generator is seeded (`np.random.default_rng(2026)`), so re-running a notebook gives the same results.
- `Race_Points` are finish-position points only (25-18-15-12-10-8-6-4-2-1). Sprint points and the fastest-lap point are excluded from the simulation pool — for example, Antonelli has 411 race points vs 442 points scored.
- DNFs count as 0 points in the simulation.

## Data files

- `F1_2026_Championship_Data.xlsx` — Race results, races 1–16.
- `F1_2026_Constructors_Data.xlsx` — Constructors race results, races 1–17.
- `F1_2026_Title_Tracker_v2.xlsx` — Weekly points tracker, drivers.
- `F1_2026_Constructors_Tracker.xlsx` — Weekly points tracker, constructors.

This is a constructed season, not the real-world 2026 season. Keep the notebooks in the same folder as these data files — the notebooks load them by filename.
