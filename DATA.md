# Data description

This file describes every data file the project uses and every field in them.

## Source

**Steam Games Dataset** by Martin Bustos (FronkonGames) on Kaggle:
https://www.kaggle.com/datasets/fronkongames/steam-games-dataset

The dataset was collected from the Steam Web API and SteamSpy. We use `games.csv`
(about 383 MB, 125,855 rows). It is not in the repository because it is larger than
GitHub's 100 MB file limit. Download it into `dataset/` and run
`python3 pipeline/build_data.py` to rebuild the two cleaned files below.

## Files

| File | Rows | What it holds |
|---|---|---|
| `dataset/games.csv` | 125,855 | Raw input. Not submitted; download it from Kaggle. |
| `static/data/games.json` | 99,754 | Cleaned data. One compact row for each eligible game. The interactive views load it. |
| `static/data/summary.json` | n/a | Pre-computed tables and the exact numbers the story quotes. The story sections load it. |

`pipeline/build_data.py` makes both cleaned files from the raw CSV. The cleaning rules are
listed in `pipeline/README.md`. In short:

1. Fix the CSV header: the column `DiscountDLC count` is split into `Discount` and `DLC count`.
2. Remove 24,579 games with the owner band `0 - 0` (SteamSpy has no estimate for them).
3. Remove 1,522 games that are in none of the ten most common genres (mostly utilities and software).
4. Keep the remaining 99,754 games. At the default threshold, 8,703 of them reach 100,000 owners.

## Raw columns used from `games.csv`

| Raw column | Used for |
|---|---|
| `Name` | `name` (kept only for games with 100,000+ owners). |
| `Release date` | `year` (the last four characters). |
| `Estimated owners` | `ownerLow`. Text in the form `"20000 - 50000"`. |
| `Price` | `price` and the price bands. |
| `Supported languages` | `languages`. A Python-style list of language names. |
| `Windows`, `Mac`, `Linux` | `platforms`. `True` or `False` for each operating system. |
| `Positive`, `Negative` | `posPct` and `reviews`. |
| `Average playtime forever` | `hours`. In minutes in the raw file. |
| `Genres` | `genreMask` and `earlyAccess`. A comma-separated list. |

We do not use the other raw columns.

## `games.json`

The file is one JSON object with four keys.

| Key | Type | Meaning |
|---|---|---|
| `meta` | object | Build information. See the `meta` table below. |
| `genres` | array of 10 strings | The ten genres, in bit order: Indie, Casual, Action, Adventure, Simulation, Strategy, RPG, Sports, Racing, Massively Multiplayer. |
| `cols` | array of 11 strings | The names of the fields in each game row, in order. |
| `games` | array of arrays | One row for each eligible game. The fields are in the order of `cols`. |

### Fields in each game row

| # | Field | Type | Unit or values | Meaning |
|---|---|---|---|---|
| 0 | `name` | string | | Game title. Empty (`""`) when the game has fewer than 100,000 owners. This keeps the file small. |
| 1 | `price` | number | US dollars, 2 decimals | List price in the dataset snapshot. `0` means free to play. |
| 2 | `ownerLow` | integer | owners | Lower bound of the SteamSpy owner band. Possible values: 0, 20,000, 50,000, 100,000, 200,000, 500,000, 1M, 2M, 5M, 10M, 20M, 50M, 100M. The site calls this **reach**. It is not sales, revenue or active players. |
| 3 | `genreMask` | integer | bitmask | Bit *i* is 1 when the game has `genres[i]`. A game can have several genres, so genre totals overlap. Always at least 1. |
| 4 | `posPct` | number | percent, 1 decimal | Positive reviews ÷ (positive + negative) × 100. `-1` when the game has fewer than 50 reviews; the site treats `-1` as missing. |
| 5 | `hours` | number | hours, 1 decimal | Average lifetime playtime, converted from minutes. |
| 6 | `platforms` | integer | 1 to 3 | Number of supported operating systems among Windows, macOS and Linux. |
| 7 | `languages` | integer | count | Number of distinct supported languages. `0` means none are listed. |
| 8 | `reviews` | integer | count | Positive + negative reviews. |
| 9 | `year` | integer | year | Release year, 1997 to 2026. The pipeline writes `0` when a release date has no year (no game in the current file). Recent years can include scheduled releases. |
| 10 | `earlyAccess` | integer | 0 or 1 | `1` when the game has the `Early Access` store label. |

### `meta`

| Field | Value | Meaning |
|---|---|---|
| `source` | text | Name of the source file. |
| `csvRows` | 125,855 | Rows read from `games.csv`. |
| `N` | 99,754 | Eligible games written to `games.json`. |
| `noEstimate` | 24,579 | Games removed because the owner band is `0 - 0`. |
| `noGenre` | 1,522 | Games removed because they are in none of the ten genres. |
| `defaultThreshold` | 100,000 | Default success threshold (owner-band lower bound). |
| `built` | 2026-10-25 | Date the pipeline ran. This is not the date Steam data was collected. |

## `summary.json`

All rates in this file are fractions from 0 to 1, rounded to 4 decimals.
A game **reaches the threshold** (is a **hit**) when `ownerLow` ≥ the threshold.

| Key | Type | Meaning |
|---|---|---|
| `meta` | object | Same as `games.json` `meta`. |
| `genres` | array of strings | Same as `games.json` `genres`. |
| `priceBands` | array of 6 strings | `Free`, `$0–5`, `$5–10`, `$10–20`, `$20–40`, `>$40`. The bands are Free (price 0), (0, 5], (5, 10], (10, 20], (20, 40] and above 40. |
| `thresholds` | array of 4 integers | Success thresholds the site offers: 100,000, 200,000, 500,000 and 1,000,000 owners. |
| `owners` | array | One entry for each owner band. See below. |
| `byThreshold` | object | One entry for each threshold, keyed by the threshold as a string (`"100000"`, ...). See below. |
| `years` | array | Release-year cohorts at the 100,000 threshold. See below. |
| `languages` | array | Language-count groups at the 100,000 threshold. See below. |
| `story` | object | Each number quoted in the story, with its definition. See below. |

### `owners[]`

| Field | Meaning |
|---|---|
| `band` | Band label, for example `0–20k`. |
| `low` | Lower bound of the band (same values as `ownerLow`). |
| `n` | Number of eligible games in the band. |
| `share` | `n` ÷ 99,754. |

### `byThreshold["<threshold>"]`

| Field | Meaning |
|---|---|
| `successful` | Number of games that reach the threshold. |
| `successfulAtMost10` | Of those games, the share priced $10 or less (free included). |
| `price` | Rate table by price band, all games. One row per band in `priceBands` order. |
| `pricePaidOnly` | The same table for paid games only (no `Free` row). |
| `genre` | One row per genre: `key`, `n`, `hits`, `rate`, and `meanMid` (the mean of the owner-band midpoints, in owners). |
| `genrePrice` | A 10 × 6 matrix. Row *i* is `genres[i]`; column *j* is `priceBands[j]`. Each cell is `{n, hits}`. |

A **rate table row** (used by `price`, `pricePaidOnly` and `languages`) has these fields:

| Field | Meaning |
|---|---|
| `key` | Group label. |
| `n` | Games in the group (the denominator). |
| `hits` | Games in the group that reach the threshold. |
| `rate` | `hits` ÷ `n`. |
| `shareOfSuccess` | `hits` ÷ all hits in the table. This is the "count" view the story warns about. |

### `years[]`

Release years with at least 100 eligible games. Fields: `year`, `n` (games released that
year) and `hits` (of those, games with 100,000+ owners).

### `languages[]`

Rate-table rows for four language-count groups: `1`, `2–4`, `5–9` and `10+`. Games with
0 listed languages are not in any group.

### `story`

Each key is one number in the story. Each value has three fields:

| Field | Meaning |
|---|---|
| `value` | The number, as a fraction from 0 to 1. |
| `n` | The denominator. |
| `definition` | The exact definition in words. |

The story text reads these values directly, so the text and the charts always agree.

| Key | Definition |
|---|---|
| `hook_successfulCostAtMost10` | Share of games with ≥100k owners priced ≤ $10, free included. |
| `counts_rate_0_5` | Paid games priced ($0, $5]: share with ≥100k owners. |
| `counts_rate_20_40` | Paid games priced ($20, $40]: share with ≥100k owners. |
| `counts_rate_free` | Free games: share with ≥100k owners. |
| `genre_rate_all_20_40` | All genres, ($20, $40]: share with ≥100k owners. |
| `genre_rate_rpg_20_40` | RPG, ($20, $40]: share with ≥100k owners. |
| `traits_hours6_allSuccessful` | Successful games with average playtime ≥ 6 hours. |
| `traits_hours6_rpg_10_20` | Successful RPGs priced ($10, $20] with average playtime ≥ 6 hours. |
| `traits_platforms2_allSuccessful` | Successful games on 2 or more operating systems. |
| `traits_platforms2_rpg_10_20` | Successful RPGs priced ($10, $20] on 2 or more operating systems. |
| `langs_paidIndie_5plus` | Paid Indie games with 5+ languages: share with ≥100k owners. |
| `langs_paidIndie_1to4` | Paid Indie games with 1–4 languages: share with ≥100k owners. |
| `longTail_under20k` | Share of eligible games in the 0–20k owner band. |
| `longTail_reach100k` | Share of eligible games with ≥100k owners. |

## Limitations

- Owner counts are SteamSpy estimate bands, not exact sales.
- Prices, languages and platforms are a snapshot. They may have changed since launch.
- Genre and price do not show studio size, so the peer groups are not limited to solo developers.
- The site shows associations. Nothing in the data shows that a price or a feature causes reach.
