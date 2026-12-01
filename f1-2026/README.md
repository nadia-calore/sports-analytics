# F1 2026 — Title Odds

Monte Carlo simulations of a constructed 2026 Formula 1 season (23 races, 6 drivers, 4 teams), based on a weekly points tracker.

## Notebooks

- `F1_2026_Championship_Weekly_Tracker.ipynb` — Drivers' championship odds. This was the first Monte Carlo simulation in the project, built to see Antonelli's odds of winning the title.
- `F1_2026_Constructors_Championship_Weekly_Tracker.ipynb` — Constructors' championship odds.
- `F1_2026_Runner_Up_Odds_Weekly_Tracker.ipynb` — Odds of finishing 2nd in the drivers' championship (P2).

## Status after Race 22 (Qatar GP)

- Drivers: Antonelli 427, Verstappen 316, Russell 282, Hamilton 275, Norris 274, Leclerc 256. Antonelli has clinched the title — 100% in the simulation, with 25 points left in the last race.
- Constructors: Mercedes 709, Ferrari 531, McLaren 456, Red Bull 456. Mercedes have clinched the title — 100% in the simulation.
- Runner-up (P2): Verstappen 100%, Russell 0%, Hamilton 0%, Norris 0%, Leclerc 0%.
- Remaining race: Abu Dhabi GP (23).

## Method

- Each simulation draws a driver's or team's points for each remaining race from their actual race results so far, and repeats that 1,000,000 times (100,000 for the championship notebook).
- The random generator is seeded (`np.random.default_rng(2026)`), so re-running a notebook gives the same results.
- `Race_Points` are finish-position points only (25-18-15-12-10-8-6-4-2-1). Sprint points and the fastest-lap point are excluded from the simulation pool — for example, Antonelli has 396 race points vs 427 points scored.
- DNFs count as 0 points in the simulation.

## Data files

- `F1_2026_Championship_Data.xlsx` — Race results, races 1–16.
- `F1_2026_Constructors_Data.xlsx` — Constructors race results, races 1–17.
- `F1_2026_Title_Tracker_v2.xlsx` — Weekly points tracker, drivers.
- `F1_2026_Constructors_Tracker.xlsx` — Weekly points tracker, constructors.

This is a constructed season, not the real-world 2026 season. Keep the notebooks in the same folder as these data files — the notebooks load them by filename.
