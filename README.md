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

## Companion Open-Source Tools, Spaces & Datasets (PipRank)

- **Play Free Online (Zero Forced Ads):** [piprank.com](https://piprank.com/) | [No-Ads Backgammon](https://piprank.com/backgammon-no-ads) | [Watch Live Games](https://piprank.com/watch-live-backgammon)
- **Interactive Calculators:** [Fair CSPRNG Dice Roller](https://piprank.com/backgammon-dice-roller) | [Pip & Keith Count](https://piprank.com/pip-calculator) | [36-Roll Hit Odds](https://piprank.com/dice-calculator) | [Doubling Cube Equity](https://piprank.com/cube-calculator) | [Elo Calculator](https://piprank.com/elo-calculator)
- **Mahbusa / Plakoto / Tapa Rules Engine:** [GitHub](https://github.com/Oreldm/mahbusa-plakoto-engine) | [Docs](https://oreldm.github.io/mahbusa-plakoto-engine/)
- **Interactive Hugging Face Space:** [huggingface.co/spaces/oreldm/backgammon-math-toolkit](https://huggingface.co/spaces/oreldm/backgammon-math-toolkit)
- **Open Datasets (CC BY 4.0):** [Kaggle Reference Dataset](https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset) | [Kaggle Mahbusa & Variants](https://www.kaggle.com/datasets/oreldm/mahbusa-plakoto-tapa-and-backgammon-variants-rules) | [Hugging Face Variants](https://huggingface.co/datasets/oreldm/mahbusa-plakoto-tapa-rules-dataset) | [Zenodo DOI](https://zenodo.org/records/25697883)
- **Engineering Write-Up (DEV.to):** [Eliminating Modulo Bias in Backgammon Dice (CSPRNG Rejection Sampling)](https://dev.to/oreldamari/eliminating-modulo-bias-in-backgammon-dice-csprng-rejection-sampling-live-spectating-in-webgl-oj3)
- **Cheat Sheet Gist:** [Doubling Cube, Keith Count & Crawford Rule](https://gist.github.com/Oreldm/707b3cd70151a317e315de74f465fc77)
