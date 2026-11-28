# Project: Sports Tournament Scheduling (GA & MA)

## Tech Stack & Environment
- Python 3.10+ (Standard library + `numpy`, `matplotlib`, `pandas`).
- Run commands from repo root.

## Architecture & Current State
- `data/`: Tournament JSON configs (`sample_tournament.json`, `tournament_8.json`, `tournament_12.json`, `tournament_20.json`).
- `tournament_engine/`: **COMPLETED**. Contains `models.py`, `config.py`, `data_generator.py`, `data_manager.py`, `match_generator.py`, `schedule.py`, `schedule_generator.py`, `validator.py`, `baseline.py`.
- `src/`: **IN PROGRESS**.
  - Completed: `constraints.py`, `fitness.py`.
  - Stubs (1-byte, need implementation): `models.py`, `data.py`, `baseline.py`, `operators.py`, `ga.py`, `local_search.py`, `ma.py`, `experiments.py`, `results.py`, `visualization.py`, `main.py`.
- `results/`: Output directory for CSV schedules and PNG plots.

## Token-Saving Rules for Claude
1. **DO NOT** scan `.pyc`, `__pycache__`, `.DS_Store`, or `data/tournament_20.json`.
2. **READ ONLY** `tournament_engine/models.py`, `tournament_engine/schedule.py`, `src/constraints.py`, and `src/fitness.py` before coding to match existing schemas.
3. Keep `src/models.py`, `src/data.py`, and `src/baseline.py` as thin wrappers/imports from `tournament_engine/` to avoid duplicate logic.

## Implementation Roadmap (Execute in Order)

### Step 1: Integration & Operators (`src/operators.py`)
- Represent individual (chromosome) using existing schedule structure from `tournament_engine/schedule.py`.
- Implement:
  - `tournament_selection(population, fitnesses, k=3)`
  - `crossover(parent1, parent2)` (order/uniform preserving match list)
  - `mutate(individual, mutation_rate)` (reassign timeslot/venue, prioritizing conflicting matches)

### Step 2: Genetic Algorithm (`src/ga.py`)
- Implement `GeneticAlgorithm` class:
  - Init population via `tournament_engine/schedule_generator.py`.
  - Track `best_individual`, `best_fitness`, and `history` (best & avg fitness per generation).
  - Support elitism (top 2 individuals preserved).

### Step 3: Local Search & Memetic Algorithm (`src/local_search.py`, `src/ma.py`)
- `local_search.py`: Hill-climbing / First-improvement swap (timeslot or venue swap on matches causing constraint violations, bounded by `max_steps`).
- `ma.py`: Extend `GeneticAlgorithm`; apply `local_search` to top $N\%$ individuals (or offspring) each generation.

### Step 4: Experiments & Visualization (`src/experiments.py`, `src/visualization.py`, `src/results.py`, `src/main.py`)
- Compare `Baseline` vs `GA` vs `MA` across `tournament_8.json`, `tournament_12.json`, `tournament_20.json` and varying hyperparameters (`pop_size`, `mutation_rate`, `ls_steps`).
- Export to `results/`:
  - `summary_metrics.csv` (Hard violations, Soft violations, Fitness, Runtime).
  - `best_schedule.csv` (Match, Round, Teams, Day, TimeSlot, Venue).
  - `convergence.png` (Fitness vs Generations: GA vs MA).
  - `schedule_grid.png` (Visual timetable matrix: TimeSlots x Venues).
- `main.py`: CLI entry point running full pipeline and printing comparison table.

## Constraints & Objectives Checklist
- Hard: No team double-booked in same timeslot; no venue double-booked in same timeslot.
- Soft: Minimum rest period between team matches; balanced game times/venues.
