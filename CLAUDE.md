# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running Notebooks

```bash
cd /Users/evanzhu/Desktop/Projects/Michelin
jupyter notebook          # open any notebook from the browser
# or launch a specific one:
jupyter notebook EDA2.ipynb
jupyter notebook DID.ipynb
```

All notebooks read from the same SQLite database. The DB path is hardcoded in most notebooks as an absolute path:
```python
DB_PATH = "/Users/evanzhu/Desktop/Projects/Michelin/michelin.db"
```
`DID.ipynb` uses a fallback search (`michelin.db` → `Data/michelin.db`) and requires the Jupyter working directory to be the project root.

## Required Python Packages

Core (always needed): `pandas`, `numpy`, `matplotlib`, `sqlite3` (stdlib)

Optional per notebook:
- `reverse_geocoder`, `pycountry` — country inference from lat/lon in `EDA.ipynb` and `EDA2.ipynb`
- `linearmodels` — TWFE panel regression in `DID.ipynb`
- `statsmodels` — imported in `DID.ipynb` (optional if using linearmodels only)
- `scikit-learn` — PSM (propensity score matching) in `EDA2.ipynb` Section 6
- `scipy` — Moran's I spatial autocorrelation in `EDA2.ipynb` Section 7
- `diff-diff` (`pip install diff-diff`) — Callaway & Sant'Anna estimator (optional, end of `EDA.ipynb`)

## Database Schema

`michelin.db` (SQLite 3) has two primary tables:

**`restaurants`** (28,787 rows): restaurant-level static attributes.
- `id` (PK), `url` (unique), `name`, `description`, `address`, `location`
- `latitude`, `longitude` (stored as text; cast with `pd.to_numeric(..., errors='coerce')`)
- `cuisine` (comma-separated list, e.g. `"Creative, Modern Cuisine"`)
- `facilities_and_services` (comma-separated list)
- `phone_number`, `website_url`, `created_at`, `updated_at`

**`restaurant_awards`** (76,717 rows): one row per restaurant × guide year.
- `id` (PK), `restaurant_id` (FK → restaurants.id), `year` (int, 2018–2026)
- `distinction`: one of `'Selected Restaurants'`, `'Bib Gourmand'`, `'1 Star'`, `'2 Stars'`, `'3 Stars'`
- `price`: raw currency symbol string (e.g. `"€€€"`, `"$$"`) — must be parsed to ordinal `price_level`
- `green_star` (0/1): Michelin sustainability award; introduced in 2021 (~2,038 total green star records)
- `created_at`, `updated_at`, `wayback_url`

## Research Context

The research question is: **does receiving a Michelin Green Star affect restaurant outcomes (primarily `price_level`)?**

The Green Star is used as a treatment in a Difference-in-Differences (DiD) framework:
- Treatment cohorts: restaurants receiving their first Green Star in 2021, 2022, 2023, or 2024.
- Control group: restaurants that never received a Green Star.
- Outcome variable: ordinal `price_level` (1–5) derived from currency-symbol price strings.
- Identification strategy: staggered adoption DiD with TWFE and Callaway & Sant'Anna as robustness checks.

**Known data issues to be aware of:**
- `DID.ipynb` has an inconsistency: the `treated` variable filters `green_gain_year == 2024` but `post` is defined as `year >= 2023`. Comments in the notebook flag this — align the policy year before using results for writing.
- PSM in `EDA2.ipynb` Section 6 uses a contamination fix: not-yet-treated control restaurants are censored at their own treatment year (otherwise post-period controls become treated units).
- Price coverage is ~72.8%; numeric range formats like `"25–50 USD"` are partially mapped but pure numeric strings (e.g. `"325 GBP"`) are dropped as `NaN`.

## Notebook Summary

| Notebook | Purpose |
|----------|---------|
| `EDA.ipynb` | Country-level panel, optional Callaway & Sant'Anna demo |
| `EDA1.ipynb` | Earlier EDA iteration |
| `EDA2.ipynb` | Main deep EDA: 8 sections covering price harmonization, panel balance, distinction transitions, Green Star diffusion, cuisine/facility correlates, PSM pre-trend checks, geospatial (Moran's I), and joint price-distinction distributions |
| `EDA21.ipynb` | Extended version of EDA2 |
| `DID.ipynb` | DiD draft: two event-study plots (random pseudo-year control; fixed 2023 cohort), TWFE via `linearmodels.PanelOLS` with restaurant + year FE and entity-clustered SEs |

## Key Variables and Conventions

- `DIST_ORDER = ['Selected Restaurants', 'Bib Gourmand', '1 Star', '2 Stars', '3 Stars']` — used throughout for ordering distinctions.
- `panel` / `panel2` — the working DataFrame merging `restaurant_awards` with `restaurants` (adds country, lat/lon, cuisine, facilities). `panel2` additionally has `first_treat` (first Green Star year, 0 for never-treated).
- `first_treat = 0` marks never-treated restaurants; non-zero is the cohort year.
- Sustainability keyword list used in description NLP: `['sustainable', 'organic', 'local', 'farm', 'garden', 'seasonal', 'vegetable', 'forage', 'wild', 'biodynamic', 'zero waste', 'eco', 'natural', 'compost', 'renewable', 'biodiversity', 'terroir']`.

## Execution Protocol

**Before executing any multi-step task**, you must first output a plan in the following format:

### Plan Format
- 📋 **Goal**: What this task aims to achieve
- 📁 **Files affected**: Files or notebooks to be created / modified / deleted
- 🔢 **Steps**: All operations listed in order
- ⚠️ **Risks**: Flag any destructive operations (e.g. overwriting the database, dropping columns)

Wait for my "confirm" or "ok" before proceeding. No further check-ins needed during execution.