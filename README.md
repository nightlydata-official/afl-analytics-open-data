
# AFL Analytics Open Data (Speccy Nightly)

Weekly AFL Elo ratings, match odds, premiership odds, Brownlow vote model and draft pick value. Updated every week from the live data on [speccynightly.com](https://speccynightly.com/data-license?utm_source=github).

Last update: **2026-12-07** · 13 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/afl-analytics-open-data/main/data/"
df = pd.read_csv(base + "elo.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/afl-analytics-open-data", "elo")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/afl-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/afl-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/afl-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786108
- Live JSON API: https://speccynightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### elo
Team Elo ratings now (all games since 2012, with the off-season regression applied before a new season).

- `data/elo.csv` (18 rows, 4 columns)

Live JSON: https://speccynightly.com/api/open?part=elo

### match-odds
Win probability and expected margin for every remaining game of the season, from the Elo model.

- `data/match-odds.csv` (207 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=match-odds

### model-tips
Every game since 2012 as the Elo model saw it before the bounce: home win probability, expected margin, the tip and the result.

- `data/model-tips.csv` (3316 rows, 11 columns)

Live JSON: https://speccynightly.com/api/open?part=model-tips

### premiership-odds
Premiership, top-4 and finals odds per club after each round, from 6,000 simulated seasons including the finals series.

- `data/premiership-odds.csv` (1422 rows, 8 columns)

Live JSON: https://speccynightly.com/api/open?part=premiership-odds

### brownlow
Predicted Brownlow votes per player per season from the Speccy Nightly vote model, with the real votes once counted.

- `data/brownlow.csv` (300 rows, 10 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow

### brownlow-backtest
Brownlow model backtest: predicted against real winner, rank of the real winner and top-10 overlap per season.

- `data/brownlow-backtest.csv` (5 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-backtest

### pick-value
Draft pick value curve: expected AFL games in the first five seasons for each National Draft pick number since 2011.

- `data/pick-value.csv` (80 rows, 4 columns)

Live JSON: https://speccynightly.com/api/open?part=pick-value

### draft-returns
National Draft returns per club since 2011: games played against what the pick numbers usually return.

- `data/draft-returns.csv` (18 rows, 6 columns)

Live JSON: https://speccynightly.com/api/open?part=draft-returns

### club-venues
Every club's win-loss record at every ground since 2012, finals included.

- `data/club-venues.csv` (328 rows, 10 columns)

Live JSON: https://speccynightly.com/api/open?part=club-venues

### milestones
Career milestones players are closest to (games, goals, disposals, tackles), with the season pace.

- `data/milestones.csv` (300 rows, 10 columns)

Live JSON: https://speccynightly.com/api/open?part=milestones

### brownlow-tracker
Brownlow Night Tracker: the model 3-2-1 for every home-and-away game of each season, with the real votes once counted.

- `data/brownlow-tracker.csv` (4119 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-tracker

### player-radar
Player Radar: position percentiles on eight axes (disposals, contested possessions, clearances, inside 50s, tackles, marks, score involvements, metres gained) for every player with 6+ games in the latest season.

- `data/player-radar.csv` (558 rows, 17 columns)

Live JSON: https://speccynightly.com/api/open?part=player-radar

### club-eras
Club eras: every club ladder finish, record, percentage, finals result, end-of-season Elo rating and coach for each season since 2012.

- `data/club-eras.csv` (270 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=club-eras

## How to cite
DOI: [10.5281/zenodo.24786108](https://doi.org/10.5281/zenodo.24786108) (Zenodo, always resolves to the latest version)


> Source: Speccy Nightly, speccynightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Speccy Nightly with a link to https://speccynightly.com.
Full terms: https://speccynightly.com/data-license

```bibtex
@dataset{afl_analytics_open_data,
  title     = {AFL Analytics Open Data (Speccy Nightly)},
  author    = {Speccy Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://speccynightly.com/data-license},
  doi       = {10.5281/zenodo.24786108}
}
```

## Notes

- Metrics are computed by Speccy Nightly from public game data; definitions and methods are on https://speccynightly.com/models.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
