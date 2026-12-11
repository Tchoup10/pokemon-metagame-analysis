# Pokémon competitive metagame analysis (R)

R functions to analyse and compare Pokémon in the competitive metagame, using the monthly usage statistics published by Smogon University from Pokémon Showdown battles.

## Status
**Work in progress.** The functions work on Smogon's monthly usage files, but the metrics and plots are still being refined. The report and code comments are written **in French**.

## What it does
- `get_pokemon_stats()`: viability ceiling, usage, rank, top abilities, items, moves and teammates for one Pokémon
- `compare_pokemon()` and `get_top_pokemon()`: compare Pokémon or list the top N of a tier
- `get_pokemon_evolution()`, `plot_pokemon_evolution()`, `compare_pokemon_evolution()`: monthly trends with plots

## Data
Monthly usage statistics (JSON) from https://www.smogon.com/stats/

## Run it
Requires R, Quarto and the packages `tidyverse`, `jsonlite`, `lubridate`.
`quarto render pokemon_metagame_analysis.qmd`

## Report
The full report with examples and plots is in [`output/pokemon_metagame_analysis.pdf`](output/pokemon_metagame_analysis.pdf).