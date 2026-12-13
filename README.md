---
license: cc0-1.0
task_categories:
- tabular-classification
tags:
- backgammon
- board-games
- probability
- game-theory
- mahbusa
- tavla
pretty_name: Backgammon Opening Rolls, Dice Probabilities & Variants
---

# Backgammon Opening Rolls, Dice Odds & Variants Dataset

Clean, structured reference dataset for Backgammon (Shesh Besh, Tavla, Short Nardy, Portes) and Mahbusa (Plakoto / Tapa) strategy analysis, machine learning, and probability notebooks.

Curated by **[PipRank: Backgammon Online](https://piprank.com)** — free online Backgammon & Mahbusa with Ranked Elo, interactive calculators, and daily puzzles.

## Files Included

1. **`backgammon_opening_rolls.csv`** — All 21 unique opening rolls (15 non-doubles + 6 doubles), standard notation (`8/5 6/5`), strategic category, explanation, and common alternatives.
2. **`backgammon_dice_hit_probabilities.csv`** — Exact 36-outcome hit probability table for every blot distance from **1 to 24 pips** (including double-roll combinations), with every hitting roll enumerated.
3. **`backgammon_bar_entry_odds.csv`** — Exact probabilities of entering 1 checker, entering 2 checkers, or dancing against 0 to 6 open home-board points.
4. **`backgammon_variants_setup.csv`** — Starting checker layouts, initial pip counts (`167` vs `360`), and blot rules comparing Classic Backgammon and Mahbusa (Plakoto / Tapa).

## Interactive Calculators & Guides
- **Interactive Dice Odds & Hit Matrix:** https://piprank.com/odds
- **Interactive 21-Roll Opening Explorer:** https://piprank.com/openings
- **Interactive Pip Count Calculator:** https://piprank.com/pip-count
- **Backgammon Rules & Visual Setup:** https://piprank.com/rules
- **Mahbusa (Plakoto / Tapa) Rules:** https://piprank.com/mahbusa
- **Play Free Online (Web / iOS / Android):** https://piprank.com/play | [App Store](https://apps.apple.com/app/id6830004627) | [Google Play](https://play.google.com/store/apps/details?id=com.oreldm.backgammon)

## License
CC0 1.0 Universal (Public Domain) — free to use in Kaggle notebooks, research, and apps.

## Visual Analysis & Jupyter Notebook

See the executed Python analysis notebook: [`backgammon_dice_odds_and_openings.ipynb`](backgammon_dice_odds_and_openings.ipynb).

![Backgammon Hit Probability & Bar Entry Odds](backgammon_odds_and_bar_entry.png)
