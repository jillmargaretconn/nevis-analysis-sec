# RIA market analysis for Nevis (SEC Form ADV, 2021–2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jillmargaretconn/nevis-analysis-sec/blob/main/nevis_ria_analysis.ipynb)

A single notebook that builds a clean firm-year table of SEC-registered investment advisers from the SEC's monthly Form ADV snapshot files, then uses it to size the RIA market, rank fast-growing and capacity-strained wealth managers, look at how they staff their teams, and produce a prioritised prospect list for Nevis.

**Notebook:** [`nevis_ria_analysis.ipynb`](nevis_ria_analysis.ipynb) (also as a PDF of the text, tables and charts, with each code cell shown as `<<code>>`: [`nevis_ria_analysis.pdf`](nevis_ria_analysis.pdf)). It has been run top to bottom, so every cell's output can be read on GitHub without running anything.

## What's inside

| Section | Content |
|---|---|
| 1–3 | Setup, config, scraping the SEC file catalog, downloading six December snapshots (2021–2026), per-year column mapping and schema check |
| 4 | Test that one snapshot per year is enough (all 12 monthly files for 2026) |
| 5–6 | Data cleaning and validation, edge cases and flags, the firm-year table, data-quality summary, two spot-checks against official Form ADV filings |
| 7 | Step 1 summary: every field, its Form ADV source, and why the extra fields were added |
| 8 | Step 2 setup: segments, wealth-manager filter, growth windows |
| 9 | Market segments: how many RIAs fall into each AUM segment |
| 10 | Question 1: fastest-growing firms (all RIAs, wealth managers, likely acquirers) |
| 11 | Question 2: capacity-strained firms, highest AUM per advisor (all RIAs, wealth managers) |
| 12 | Question 3: under-staffed firms, AUM growing faster than advisors (all RIAs, wealth managers, advisor vs support staff, large advisor drops) |
| 13–14 | Beyond the brief (wealth managers only): people and workforce lens; prospect scoring, best target segment, priority prospects, hypotheses scorecard, tier-2 targets |
| 15 | Answers to the brief's questions (strict answer first, then the extra analysis) and recommendations with a start list for Nevis |
| 16–18 | Closing: assumptions, limitations and next steps, AI usage (including the full prompt), Assumptions & Decisions log |

## How to run

**Google Colab:** click the badge above, then *Runtime → Run all*. The first cell installs the packages that a fresh Colab runtime doesn't have.

**Locally:**

```bash
git clone https://github.com/jillmargaretconn/nevis-analysis-sec.git
cd nevis-analysis-sec
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook nevis_ria_analysis.ipynb
```

**SEC User-Agent.** The SEC blocks requests without a descriptive User-Agent (a name and an email). Set it before running, either by editing `SEC_USER_AGENT` in the config cell or with an environment variable:

```bash
export SEC_USER_AGENT="Your Name your.email@example.com"
```

**Run time and disk.** The first run downloads 17 data files (about 125 MB) into `data/` and takes a few minutes; later runs reuse the cache and finish in about a minute. Only the needed columns are read, so memory stays well within Colab's free tier.

## Outputs (`outputs/`)

| File | Content |
|---|---|
| `firm_year.parquet` | Clean firm-year table, all 104 columns (one row per firm per December snapshot) |
| `firm_year.csv.gz` | Same table as a gzip-compressed CSV (without the per-client-type 5D detail and raw text fields). Unzip it for Excel, or read it directly with `pd.read_csv` |
| `top10_growth_{1,3,5}y.csv` | Fastest-growing wealth managers per segment (plus `_unfiltered` versions) |
| `top10_aum_per_advisor_{all,wm}.csv` | Highest AUM per advisor per segment, all firms and wealth managers only |
| `top10_understaffed_{1,3,5}y.csv` | AUM growth minus advisor growth per segment (plus `_unfiltered` versions) |
| `people_quadrants_latest.csv` | People-lens metrics and quadrant for each wealth manager with 10+ employees |
| `top10_double_constrained_{1,3,5}y.csv`, `support_heavy_3y.csv` | Firms constrained on both advisors and support staff; firms that added support staff while advisors were flat or down (12.3) |
| `large_advisor_drop_{1,3,5}y.csv` | Firms whose advisor count fell by more than half, with the likely explanation (12.4) |
| `prospect_signals_all.csv`, `priority_prospects.csv` | Prospect signals for every firm, and the tier-1 top-25 list (with verified websites) |
| `tier2_targets.csv` | Tier-2 firms: left and came back, or likely acquirers, with best-target tests and verified websites (14.5) |
| `hypotheses_scorecard.csv`, `assumptions_decisions.csv` | Scorecard and full decisions log |

## Data notes

* Source: [SEC: Information About Registered Investment Advisers and Exempt Reporting Advisers](https://www.sec.gov/data-research/sec-markets-data/information-about-registered-investment-advisers-exempt-reporting-advisers). Column headers are Form ADV Part 1A item numbers ([form](https://www.sec.gov/files/formadv-part1a_1.pdf)).
* Registered-adviser files only. Exempt reporting advisers don't answer Item 5, so they have no AUM, client or employee data.
* The SEC does not guarantee the data's accuracy. Outliers are flagged in the table, not edited.
* `PROMPT.md` holds the brief given to the AI assistant that helped build this. See the AI usage section in the notebook.
