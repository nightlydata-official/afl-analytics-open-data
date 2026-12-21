
# AFL Analytics Open Data (Speccy Nightly)

Weekly AFL Elo ratings, match odds, premiership odds, Brownlow vote model and draft pick value. Updated every week from the live data on [speccynightly.com](https://speccynightly.com/data-license?utm_source=github).

Last update: **2026-12-21** · 41 tables · License: **CC BY 4.0**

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

- `data/match-odds.csv` (207 rows, 10 columns)

Live JSON: https://speccynightly.com/api/open?part=match-odds

### model-tips
Every game since 2012 as the Elo model saw it before the bounce: home win probability, expected margin, the tip and the result.

- `data/model-tips.csv` (3316 rows, 13 columns)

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
Brownlow Night Tracker: the model's 3-2-1 for every home-and-away game of each season (the three players with the most expected votes), with the real votes once counted.

- `data/brownlow-tracker.csv` (4119 rows, 11 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-tracker

### player-radar
Player Radar: position percentiles (our calculation, no raw AFL stats) on eight axes (disposals, contested possessions, clearances, inside 50s, tackles, marks, score involvements, metres gained) for every player with 6+ games in the latest season.

- `data/player-radar.csv` (558 rows, 17 columns)

Live JSON: https://speccynightly.com/api/open?part=player-radar

### club-eras
Club eras: every club's ladder finish, record, percentage, finals result, end-of-season Elo rating and coach for each season since 2012.

- `data/club-eras.csv` (270 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=club-eras

### elo-history
Elo history: one row per club per game played since 2012 (finals included), with both clubs' Elo before the bounce, the ground edge, win probability, expected margin, the score and the Elo after.

- `data/elo-history.csv` (6196 rows, 23 columns)

Live JSON: https://speccynightly.com/api/open?part=elo-history

### model-season-record
Elo model record per season since 2012: games, correct tips (a draw counts as correct), accuracy, bits, mean absolute margin error and Brier score, with home-and-away and finals splits.

- `data/model-season-record.csv` (15 rows, 11 columns)

Live JSON: https://speccynightly.com/api/open?part=model-season-record

### model-round-record
Elo model record per round since 2012: games, correct tips, accuracy, bits and mean absolute margin error for every round and finals week.

- `data/model-round-record.csv` (408 rows, 8 columns)

Live JSON: https://speccynightly.com/api/open?part=model-round-record

### model-calibration
Elo model calibration per season since 2012: games grouped by the favourite's pre-game win probability in 5-point bands, with the mean predicted probability and how often the favourite actually won.

- `data/model-calibration.csv` (143 rows, 8 columns)

Live JSON: https://speccynightly.com/api/open?part=model-calibration

### club-model-record
Each club's season against the Elo model since 2012: expected wins from pre-game probabilities, wins above expected, record as favourite and as underdog (upset wins), average real and expected margin.

- `data/club-model-record.csv` (270 rows, 16 columns)

Live JSON: https://speccynightly.com/api/open?part=club-model-record

### strength-of-schedule
Strength of schedule per club per season since 2012 (home-and-away): average pre-game Elo of opponents, wins a 1500-rated team would expect from the same fixture and venues, the edge against the league mean and a hardest-draw rank.

- `data/strength-of-schedule.csv` (270 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=strength-of-schedule

### venue-profiles
Every ground used since 2012: games, seasons, finals, average total score and winning margin, home win rate, and the real home margin against the margin the Elo model expected.

- `data/venue-profiles.csv` (27 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=venue-profiles

### club-head-to-head
Head-to-head record of every club against every other club since 2012 (finals included): games, wins, losses, draws, points for and against, finals meetings, first and last meeting.

- `data/club-head-to-head.csv` (306 rows, 14 columns)

Live JSON: https://speccynightly.com/api/open?part=club-head-to-head

### club-season-splits
Club season splits since 2012 (finals included): home and away records, interstate games and wins, close games (12 points or less), wins and losses by 40+ points, longest winning and losing streaks.

- `data/club-season-splits.csv` (270 rows, 17 columns)

Live JSON: https://speccynightly.com/api/open?part=club-season-splits

### ladder-by-round
The AFL ladder after every completed home-and-away round since 2012: position, played, wins, losses, draws, premiership points, points for and against, percentage.

- `data/ladder-by-round.csv` (6214 rows, 12 columns)

Live JSON: https://speccynightly.com/api/open?part=ladder-by-round

### league-seasons
League summary per season since 2012: games, average total score and winning margin, goals and behinds per game, goal accuracy, home win rate, draws, share of close games, minor premier, premiers and runner-up.

- `data/league-seasons.csv` (15 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=league-seasons

### ladder-projection
Projected ladder for the coming season from 10,000 Elo simulations of the fixture: expected wins and position, minor premiership, top-4, top-8 and wooden spoon chances, the probability of every finishing position, and the projected own draft pick with its value on our pick curve.

- `data/ladder-projection.csv` (18 rows, 37 columns)

Live JSON: https://speccynightly.com/api/open?part=ladder-projection

### fixture-difficulty
Fixture difficulty for the coming season, one row per club: wins a 1500-rated team would expect from the club's exact fixture, the edge against the league mean, a hardest-draw rank, interstate trips, double-up opponents and difficulty by six-round block.

- `data/fixture-difficulty.csv` (18 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=fixture-difficulty

### fixture-difficulty-games
Fixture difficulty for the coming season, one row per club per game: opponent, venue, the club's Elo win probability, a 1500-rated team's win probability, difficulty 0-100, interstate trip and days of rest.

- `data/fixture-difficulty-games.csv` (414 rows, 16 columns)

Live JSON: https://speccynightly.com/api/open?part=fixture-difficulty-games

### brownlow-match-model
Brownlow vote model for every player in every home-and-away game since 2022: expected votes and the probability of 3, 2 and 1 votes, with the real votes once counted.

- `data/brownlow-match-model.csv` (47006 rows, 13 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-match-model

### brownlow-club-splits
Brownlow vote model per club per season since 2022: total predicted votes, real votes once counted, and the club's top player by predicted and by real votes.

- `data/brownlow-club-splits.csv` (90 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-club-splits

### brownlow-win-probability
Brownlow win probability per season since 2022 from 4,000 simulated counts of the vote model, for the top 25 players by expected votes (and anyone else who wins a simulated count); a tie counts as a win for every tied player, so a season can add up to slightly more than 1.

- `data/brownlow-win-probability.csv` (126 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=brownlow-win-probability

### player-similarity
Player similarity for every player with 8+ games in the latest season: the five closest player-seasons since 2012 on a standardised 16-measure profile, with a 0-100 match score and shared strengths (no raw stats).

- `data/player-similarity.csv` (2570 rows, 12 columns)

Live JSON: https://speccynightly.com/api/open?part=player-similarity

### player-grades
Player grades per season since 2012 (our calculation, no raw stats): each player with 6+ games graded 0-100 as the mean percentile on the seven measures of his position, with tier and rank among his position.

- `data/player-grades.csv` (7946 rows, 11 columns)

Live JSON: https://speccynightly.com/api/open?part=player-grades

### milestones-reached
Career milestones reached each season since 2012 (games, goals, disposals, tackles): one row per player, stat and milestone passed in that season.

- `data/milestones-reached.csv` (4560 rows, 6 columns)

Live JSON: https://speccynightly.com/api/open?part=milestones-reached

### pick-value-curves
Draft pick value curves for National Draft picks 1-80: expected AFL games after 1 to 5 seasons for each pick number, and a value index with pick 1 = 1000.

- `data/pick-value-curves.csv` (80 rows, 7 columns)

Live JSON: https://speccynightly.com/api/open?part=pick-value-curves

### draft-class-returns
National Draft returns per draft year since 2011: picks compared, seasons counted, games played against what the pick numbers usually return, and how many picks played a game.

- `data/draft-class-returns.csv` (15 rows, 7 columns)

Live JSON: https://speccynightly.com/api/open?part=draft-class-returns

### fantasy-projections
Our model's projected averages for the coming season in SuperCoach and AFL Fantasy for every listed player, with a low-high range and our estimated SuperCoach starting price (no official averages or prices).

- `data/fantasy-projections.csv` (1336 rows, 10 columns)

Live JSON: https://speccynightly.com/api/open?part=fantasy-projections

### fantasy-model-backtest
Backtest of our fantasy projection model per game and season: mean absolute error and correlation against last-season baselines, and the share of projections within 10 points.

- `data/fantasy-model-backtest.csv` (12 rows, 9 columns)

Live JSON: https://speccynightly.com/api/open?part=fantasy-model-backtest

### fantasy-captains
Captain picks for every round of the coming season: the top 10 by our projected SuperCoach average times an opponent factor, with the opponent and home or away.

- `data/fantasy-captains.csv` (240 rows, 11 columns)

Live JSON: https://speccynightly.com/api/open?part=fantasy-captains

### aflw-club-seasons
AFLW club seasons since 2017: ladder finish, record, premiership points, percentage, finals games and wins, finals result and premiership for every club and season.

- `data/aflw-club-seasons.csv` (158 rows, 15 columns)

Live JSON: https://speccynightly.com/api/open?part=aflw-club-seasons

### aflw-ladder-by-round
The AFLW ladder after every completed home-and-away round since 2017: position, played, wins, losses, draws, premiership points, points for and against, percentage.

- `data/aflw-ladder-by-round.csv` (1504 rows, 13 columns)

Live JSON: https://speccynightly.com/api/open?part=aflw-ladder-by-round

### aflw-head-to-head
AFLW head-to-head record of every club against every other club since 2017 (finals included): games, wins, losses, draws, points for and against, finals meetings, first and last meeting.

- `data/aflw-head-to-head.csv` (306 rows, 13 columns)

Live JSON: https://speccynightly.com/api/open?part=aflw-head-to-head

## Point-in-time and versions

- Data as of: **2026-12-21T10:05:40Z** (time of this export, UTC). Each table reflects Speccy Nightly's live data at that moment; the most recent data refresh behind these tables was 2026-12-21T09:33:03.398Z (per table: `datapackage.json`, field `data_as_of`).
- Model version: `elo:k40-hga60-travel66-reg0.3; brownlow:fit-2026-12-16; code 61bc9a0a` (model identifiers published by the site's open API and the short hash of the site code in production when the export ran). The same value is in `datapackage.json` (`model_version`).
- This GitHub / Hugging Face / Kaggle copy is **overwritten every week** and current-season tables are recomputed, so figures can change between weeks (late corrections, model retraining). For point-in-time research (backtests, reproducible papers) use the **monthly Zenodo versions**: each one is frozen, never edited, and has its own DOI (all versions: https://doi.org/10.5281/zenodo.24786108).
- Game, match and fight times: `start_utc` and `end_utc` are ISO 8601 UTC. `end_utc` is filled only from a recorded time (never estimated) and is empty when unknown or when the game has not finished.
  - start_utc: Scheduled bounce time of every game from the official fixture, stored in UTC (no estimate); null only while a time is still to be confirmed.
  - end_utc: Recorded from the 2027 season (time our live tracker first saw the game over, polled about every minute during games: the feed's own update time when it falls between two polls, else the poll time); null for earlier games, games still to play and any game whose finish was not seen live. Never estimated.
  - `match-odds`: end_utc filled in 0 of 207 rows
  - `model-tips`: end_utc filled in 0 of 3316 rows
  - `brownlow-tracker`: end_utc filled in 0 of 4119 rows
  - `elo-history`: end_utc filled in 0 of 6196 rows
  - `fixture-difficulty-games`: end_utc filled in 0 of 414 rows
  - `brownlow-match-model`: end_utc filled in 0 of 47006 rows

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
