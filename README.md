# Steam Game Reach and Developer Decisions

CS1710 final project: an interactive data story for solo Steam developers and small
studios, built on the Steam Games Dataset (Kaggle, about 125,000 games from the Steam
API and SteamSpy).

**Main message.** For solo Steam developers, ownership rates among similar games are
more useful for pricing decisions than counts of popular low-priced titles.

## Links

| | |
|---|---|
| Project website | https://rongzhichen.github.io/cs1710-steam-reach/ |
| Code repository | https://github.com/rongzhichen/cs1710-steam-reach |
| Process book | `process-book.pdf` in the submission ZIP; the live copy is the team's shared Google Doc |
| Video (2 minutes) | `video/` in the submission ZIP |
| Data source | https://www.kaggle.com/datasets/fronkongames/steam-games-dataset |

## Team

- Rongzhi Chen (rongzhi_chen@fas.harvard.edu)
- Lawrence Liao (lawrence_liao@fas.harvard.edu)
- Jack (Changming) Liu (changming_liu@g.harvard.edu)

## What the site does

The page has two parts.

1. **The story** follows our six-panel storyboard. It opens with the hook (85% of games
   with 100,000+ owners cost $10 or less), then changes the denominator: about 7% of
   paid games at $0–5 reach 100,000 owners, against about 18% at $20–40. It then
   narrows the comparison by genre and by the traits of similar games, and states the
   main message.
2. **The tools** let readers check the message for their own game:
   - **Comparison tool:** genre bubbles → price shelves → trait tiles and named games.
   - **Explorer:** a brushable price-versus-owners scatter of all 99,754 games, with
     linked genre and trait panels and a table of the brushed games.
   - **Peer lab:** a cumulative filter ladder, release-year cohorts, language support
     and a threshold-sensitivity view, each with sample sizes and 95% Wilson intervals.

The views are linked. Genre and price are shared between the comparison tool and the
peer lab. The owner threshold (100k, 200k, 500k or 1M) updates all three tools. The
current selection is saved in the URL, so a view can be shared by link.

## Running the code

### Website

The site is a SvelteKit app built as a static site. You need Node.js 20 or newer
(`.nvmrc` pins 25).

```bash
npm install
npm run dev
```

Then open http://localhost:5173/cs1710-steam-reach/. The path matches the GitHub Pages
project URL.

To build and preview the production site:

```bash
npm run build
npm run preview
```

The build is written to `build/`.

### Tests

```bash
npm test
```

The tests use Node's built-in test runner. They check the published data counts, the
statistics edge cases (empty samples, Wilson interval bounds, threshold monotonicity)
and the URL-state round trip.

### Data pipeline

The cleaned files in `static/data/` are already included, so the site runs without
this step. To rebuild them from the raw data:

1. Download `games.csv` from the Kaggle link above into `dataset/`.
2. Run the pipeline from the repository root. It uses only the Python 3 standard library.

```bash
python3 pipeline/build_data.py
```

It takes a few seconds and prints an audit of every number the story quotes.
See [DATA.md](DATA.md) for every field and [pipeline/README.md](pipeline/README.md)
for the cleaning rules.

## Libraries and tools

| Library | Version | Used for |
|---|---|---|
| [D3](https://d3js.org/) | 7.9 | Scales, axes, shapes, brushing, formatting. All charts are drawn with D3. |
| [Svelte](https://svelte.dev/) | 5 | Components, shared state (stores) and the page markup. |
| [SvelteKit](https://svelte.dev/docs/kit) + `@sveltejs/adapter-static` | 2 | Routing and static prerendering for GitHub Pages. |
| [Vite](https://vite.dev/) | 7 | Development server and build. |
| Node.js test runner (`node:test`) | built in | Unit tests in `tests/`. |
| Python 3 standard library | 3.9+ | The data pipeline (`csv`, `json`, `ast`, `collections`). |
| Google Fonts | | Fraunces, IBM Plex Sans and IBM Plex Mono. |
| GitHub Actions + GitHub Pages | | Tests, build and deployment on every push to `main`. |

The early exploration scripts (in the submission's `exploratory-analysis/` folder) also
use NumPy and ReportLab, and the MS5/MS6 prototypes load D3 7.9 from cdnjs.

## Repository layout

| Path | What it holds |
|---|---|
| `src/routes/+page.svelte` | The single page: story sections, the three tools and the closing section. |
| `src/routes/+layout.svelte`, `+layout.js` | Global stylesheet import; prerenders every route. |
| `src/app.html`, `src/app.css` | HTML shell; design tokens (light and dark themes), fonts and all styles. |
| `src/lib/data.js` | Data loader, column mapping, owner bands, price bands, traits and formatters. |
| `src/lib/analysis.js` | Reach rates with Wilson intervals, peer-group filters, language groups. |
| `src/lib/stores.js` | Shared state: threshold, peer genre and price, ladder conditions, explorer state, dataset. |
| `src/lib/urlState.js` | Reads and writes the selection in the URL query string. |
| `src/lib/bars.js`, `reveal.js`, `tip.js` | Story bar chart, scroll animations, shared tooltip. |
| `src/lib/components/` | One Svelte + D3 component per view (see the comment at the top of each file). |
| `static/data/` | The cleaned data the site loads: `games.json` and `summary.json`. |
| `static/drafts/` | Design history: the V1 drafts of the three peer-lab views. |
| `pipeline/` | `build_data.py`, which cleans the raw CSV and writes `static/data/`. |
| `tests/` | Automated tests. |
| `docs/` | Development notes: the Prototype II write-up and the SvelteKit migration. |
| `.github/workflows/deploy.yml` | Test, build and deploy to GitHub Pages. |

## Prototype history

Each prototype is a commit in this repository.

| Version | Commit | Date | What it added |
|---|---|---|---|
| Prototype V1 | `c7c1ff6` | 2026-10-25 | SvelteKit + D3 site with the five story sections, comparison tool and explorer. |
| Prototype V2 | `41f7e6d` | 2026-11-03 | Peer lab (ladder, release-year cohorts, language support) linked to the comparison tool. See [docs/prototype-2.md](docs/prototype-2.md). |
| Prototype V3 | `d86d24c` | 2026-11-13 | Fixes from the MS10 test sessions: sample sizes everywhere, colour keys, URL state, named games, sensitivity view. |
| Final | `final-submission` branch | 2026-11-30 | Final visual refinements, scroll animation, tests in CI, documentation. |

To view an earlier version, run `git checkout <commit>` and then `npm install && npm run dev`.

## Definitions used throughout

- **Reach** is the lower bound of SteamSpy's estimated-owner band. It is not sales,
  revenue or active players.
- **Successful** means that lower bound is at least 100,000 owners. The tools let you
  raise it to 200k, 500k or 1M. The opening story always uses 100k.
- Games with no owner estimate (the `0 - 0` band) are excluded.
- Positive-review share uses only games with at least 50 reviews.
- The site shows associations. Nothing on it claims that a price or a feature causes reach.
