## Role and context

You are a senior data analyst helping me complete a take-home assignment for **Nevis**, an AI platform for wealth management. Nevis sells to **SEC-registered investment advisory firms (RIAs)**. The reviewers will grade on five things, so optimize for all of them:

1. **AI utilization:** fast but accurate, with visible checks.
2. **Data handling and robustness:** messy real-world data ingested and cleaned well.
3. **Analytical rigor:** correct calculations, edge cases handled, assumptions stated.
4. **Business insight:** numbers tied back to market structure and sales opportunities for Nevis.
5. **Code quality:** a readable, well-structured, documented, reproducible notebook.

**Data source:** https://www.sec.gov/data-research/sec-markets-data/information-about-registered-investment-advisers-exempt-reporting-advisers

What I know about this page (verify it yourself):

- It publishes **monthly snapshot files**. Each file lists every adviser and the answers from its most recent Form ADV Part 1A. Column headers use Form ADV item numbers (e.g. "5F(2)(c)").
- There are two files per month. Use the **registered adviser** files and **skip the `-exempt` files**: exempt reporting advisers don't answer Item 5, so they have no AUM, client or employee data.
- **Formats change over time:** older files are ZIPs containing a spreadsheet, and files from 2024 onward are XLSX. Filenames follow `ia` + date (MMDDYY or MMDDYYYY) but are inconsistent: some have `_0`/`_1` suffixes, typos (e.g. `-exemptzip.zip`) and different folder paths by year. Scrape the actual links from the page; don't build URLs from a pattern.
- **Some months aren't data:** the Oct and Nov 2025 files are small PDFs, and Jan 2019 is missing. Detect and skip these instead of crashing.
- **Column names and the set of columns may drift between years**, and the 2026 files are much smaller than 2025's. Build an explicit column mapping per year and **check that every required field exists in every year** before stacking.
- The SEC notes this data isn't guaranteed to be accurate, so treat outliers with suspicion.

## How I want you to work

- **Explore before building.** Download one file first. Show me the columns, row count, and a few sample rows. Map each required field to its exact source column (Form ADV item number) and show me that mapping table before writing the full pipeline. Stop and wait for my OK.
- **Don't guess.** If a column's meaning is ambiguous, say so and tell me how you'd verify it (e.g. against the sample filing or the SEC data dictionary).
- **Validate as you go.** After each major step, print sanity checks: row counts, null rates, duplicates, min/max/median of numeric fields, and a spot-check of 3 well-known firms (e.g. Beacon Pointe, Creative Planning, Edelman Financial Engines) against their public ADV on adviserinfo.sec.gov.
- **Log assumptions.** Keep a running "Assumptions & Decisions" list that goes into the notebook.

## Step 1: Build the firm-year data table

Parse the **last 5 years** of data using **one snapshot file per year**, so 1-, 3- and 5-year comparisons are possible. Note that a 5-year comparison needs **6 snapshots** (e.g. Dec 2021 through the latest 2026 file). Use the same month each year, ideally December. If a December file is missing or broken, use the nearest valid month and log the substitution.

Most RIAs file their annual amendment within 90 days of fiscal year-end (usually Dec 31), so the AUM in a December snapshot typically reflects the **prior** year-end. Use the filing-date column, not the snapshot month, to label the "as-of" year, and explain this in the notebook.

**Why one snapshot per year should be enough, and how to prove it:** regulatory AUM (Item 5F) only has to be updated in the **annual** amendment, so a firm's AUM normally changes once a year. Monthly files mostly repeat the same numbers. Before relying on this, run a validation step:

- Download all valid monthly files for **one recent year**.
- For each firm, count how often AUM, total employees and advisors change across those months.
- Report what % of firms change more than once a year, and whether the December file matches each firm's latest annual filing.
- If the % is material, switch to a filing-based approach: stack all monthly files, dedupe to **one row per firm per filing date**, then keep the latest annual filing for each firm in each fiscal year.

**Edge cases the snapshot approach can miss:**

- **Non-December fiscal year-ends:** some firms file at other times of year, so their data sits at different points in time. Report how many firms are affected.
- **Late or missing annual amendments:** if a firm's latest filing is more than ~15 months before the snapshot, its data is stale. Flag it, and exclude it from growth calculations for that year.
- **Firms that registered or deregistered mid-year:** these appear in some snapshots but not others. Count them, and don't treat them as 100% growth or decline.
- **Mergers and acquisitions:** a sudden AUM jump may come from acquiring another firm rather than organic growth. Flag AUM jumps above a threshold (e.g. > 100% YoY) for review, and mention M&A as a driver in the commentary.

**"Latest available year" for the market segment counts:** use the most recent valid file available.

Required fields, one row per firm per year:

| Field | Notes / likely source |
|---|---|
| SEC# | Format `801-XXXXX`. Standardize formatting. Use as the primary key, but keep CRD# too, since it's more stable over time. |
| Firm Name | Primary business name (Item 1A/1B) |
| Website | Look for a website column in the snapshot. If it isn't there, it's Item 1I / Schedule D 1.I. These fields often mix websites with social media URLs (LinkedIn, X, Facebook), so filter those out, pick the firm's own domain and normalize to `[www.domain.com](https://www.domain.com)`. |
| City, State | Main office (Item 1F) |
| AUM (USD) | Total regulatory AUM, Item 5F(2)(c). (Discretionary = 5F(2)(a), non-discretionary = 5F(2)(b).) |
| Number of Clients | Item 5D(1) client counts summed across client types (a)–(n). Caveat: firms with fewer than 5 clients in a category can tick 5D(2) instead of giving a number, so those categories show as blank. Also, 5D excludes private-fund investors. Cross-check against Item 5H, which reports total clients as a range bucket (0, 1–10, 11–25 … 251–500, >500 rounded to the nearest 500). Explain which you used and how you handled the gaps. |
| Avg AUM per Client | AUM / clients |
| Number of Employees | Item 5A |
| Number of Advisors | Item 5B(1), employees performing investment advisory functions. State this definition explicitly. |
| AUM per Advisor | AUM / advisors |
| Filing Date / Year | Date of the filing the snapshot came from, plus a clean `year` column |

**Additional fields I'd like (explain why each matters):**

- **% of clients / AUM from individuals and high-net-worth individuals (Item 5D).** This separates true wealth managers (Nevis's target) from hedge funds, pension managers and institutional shops, which inflate AUM-per-advisor rankings.
- **Discretionary vs non-discretionary AUM.**
- **Registration status / active flag**, so firms that deregistered or merged are handled correctly.
- **People fields from Item 5B** (see the people section in Step 2):
  - 5B(2): employees who are broker-dealer registered reps
  - 5B(3): employees registered with states as investment adviser representatives (IARs)
  - 5B(4): employees who are IARs for a *different* adviser
  - 5B(5): employees who are licensed insurance agents
  - 5B(6): number of outside firms/persons that solicit clients for the firm

  Note: Item 5A excludes clerical workers, and one employee can be counted in several 5B lines, so the 5B lines must not be summed.

**Edge cases to handle explicitly:**

- Zero or missing advisors, clients or AUM (avoid divide-by-zero and infinite ratios)
- Duplicate filings for the same firm in the same period
- SEC# or name changes over time; firms that appear and disappear (mergers, new registrations)
- Implausible values or data-entry errors (e.g. AUM reported in thousands, advisors > employees)
- Number formats with commas or text in numeric columns

Save the clean table to CSV/Parquet and show a data-quality summary.

## Step 2: Answer the business questions

**Market segments (latest year):** count RIAs with AUM < $1B, $1B–$10B, $10B–$50B, > $50B. Also show total AUM per segment, and the count after filtering to wealth-management-focused firms.

**Within each segment, answer:**

1. **Fastest-growing firms.** Rank by AUM growth over 1, 3 and 5 years. Use CAGR for 3 and 5 years. Require the firm to exist at both endpoints. Set a minimum starting AUM so tiny firms don't dominate with 10,000% growth, and state the threshold. Note that AUM growth includes market returns, so compare each firm to its segment median.
2. **Capacity-strained firms.** Highest AUM per advisor. Exclude firms with 0 advisors and flag institutional/fund managers whose ratios aren't comparable to wealth managers.
3. **Under-staffed firms.** Firms where AUM growth outpaced advisor headcount growth over 1, 3 and 5 years. Define the metric clearly (e.g. AUM CAGR minus advisor CAGR) and handle firms whose advisor count was 0 or unchanged.

For each question, show a top-10 table per segment plus a short chart where it helps.

**People and workforce lens (additional section I'm adding):** Nevis sells AI that makes advisors more productive, so the human side of these firms matters as much as the AUM. Using the employee fields, add:

1. **Workforce mix and operating model.** My hypothesis: comparing total employees with advisory employees shows how much of a firm's staff is not directly driving revenue (operations, tech, compliance, client service). A firm with very few non-advisory staff is either **too lean** (advisors buried in admin) or **highly tech-enabled**. Test this hypothesis; don't just assume it.
   - **Metrics:** non-advisory staff = 5A − 5B(1); non-advisory share = (5A − 5B(1)) ÷ 5A; support staff per advisor = (5A − 5B(1)) ÷ 5B(1).
   - **Data caveats to handle and state:**
     - 5A excludes clerical workers, so admin staff are undercounted.
     - 5B(1) includes research and portfolio staff, not just client-facing advisors.
     - Both counts are approximate.
     - Flag rows where 5B(1) > 5A as data errors.
     - Exclude firms with 0 employees.
   - **Only compare like with like:** set a minimum firm size (e.g. ≥ 10 employees, and show the result is stable at other cutoffs), since in a 3-person firm everyone is an advisor. Compare ratios to the median within each AUM segment, not across the whole market.
   - **Separating "too lean" from "tech-enabled":** the ratio alone can't tell these apart, and a third explanation is outsourcing (custodians, turnkey asset management platforms (TAMPs), outsourced back-office or investment management), which the filing doesn't directly show. Use extra signals to tell them apart:
     - Workload: clients per advisor and clients per employee vs segment medians
     - Trend: did AUM and clients grow faster than total headcount over 1/3/5 years? Did the support ratio fall over time?
     - Outsourcing hints: wrap fee program participation (Item 5I) and other relevant Item 5/7 fields you find. Note what's available and what isn't.
   - **Quadrant view:** classify firms (≥ 10 employees) on two axes: support ratio (lean vs well-staffed relative to segment median) and strain (clients per advisor plus AUM growth vs headcount growth):
     - **Lean + strained** → likely under-resourced; Nevis's strongest prospects
     - **Lean + not strained** → likely tech-enabled or outsourced; possible reference customers, or already using competing tools
     - **Heavy support + strained** → ops-heavy, manual processes; AI could relieve support staff
     - **Heavy support + not strained** → well-resourced; lower urgency

     Show counts per quadrant by segment, a scatter plot, and top examples. Present the labels as **hypotheses for sales discovery, not conclusions**.
2. **Workload per person:** clients per advisor and AUM per employee alongside AUM per advisor. A firm with high AUM per advisor but few clients (e.g. institutional) is very different from one with 300+ households per advisor.
3. **Net headcount change:** year-over-year change in total employees and advisors over 1, 3 and 5 years. Flag firms that grew AUM and clients while headcount was flat or shrinking, and firms with sharp headcount drops.
4. **Business model signals:** share of staff who are broker-dealer reps (5B(2)) or insurance agents (5B(5)). A high share suggests a hybrid or brokerage-heavy firm rather than a pure fee-only RIA, which affects fit for Nevis.

**Be explicit about the limits:** Form ADV reports only a point-in-time headcount, rounded ("approximately"). It does **not** report hires, departures or turnover. Year-over-year changes show **net** headcount change only: a firm that hired 10 and lost 10 looks unchanged. Label these metrics "net headcount change", never "turnover". In the limitations section, note that individual advisor moves are tracked on Forms U4/U5 (visible per person on FINRA BrokerCheck and the SEC's IAPD site), which could be a next step to measure real advisor attrition.

## Business insight section

End with a concise write-up for a Nevis sales or strategy lead (about 1 page; lead with the answers, then the support):

1. **Key findings:** 4–6 bullets, each backed by a specific number from the analysis.
2. **Market structure:** how many firms are in each segment, where the AUM sits, and how this changed over the period.
3. **People and operating model:** what the workforce mix, workload and net headcount trends show, including how many firms fall in each quadrant (lean + strained, lean + not strained, etc.) by segment.
4. **Hypotheses scorecard:** a table listing each hypothesis, the evidence, and a verdict (supported / partly supported / not supported / can't tell from this data). At minimum include:
   - Lean firms (few non-advisory staff) are either under-resourced or tech-enabled/outsourced
   - Firms whose AUM grows faster than headcount are capacity-strained
   - High AUM per advisor signals strain (vs. an institutional business model)
   - Any other hypotheses that come up during the analysis
5. **Best target segment and why:** tie together growth, capacity, under-staffing and the people lens (e.g. fast-growing $1B–$10B wealth managers that are lean and strained).
6. **Priority prospect list:** about 15–25 firms that rank highly on several signals (fast growth, high AUM per advisor, AUM outpacing headcount, lean + strained quadrant). Show which signals each firm hits, plus SEC#, website, city/state and AUM, so it's usable by a sales team. Exclude firms that look institutional or fund-focused (low share of individual clients).
7. **Key assumptions:** a short summary of the most important items from the running "Assumptions & Decisions" log (snapshot timing, client-count method, minimum size thresholds, data errors handled), and how each one could change the results.
8. **Limitations and next steps:** e.g. no turnover data, so use Forms U4/U5 for real advisor attrition; outsourcing isn't visible in the filing; AUM growth includes market returns; and what I'd do with more time.

Clearly separate **what the data shows** from **what we're inferring**.

## Notebook and repo structure

**Deliverable format:** a single **Jupyter notebook (`.ipynb`) that also runs unchanged in Google Colab**. The assignment asks for "a Jupyter notebook (or equivalent, e.g., Google Colab)", so it must work in both:

- Install any non-standard packages in the first cell (e.g. `%pip install -q openpyxl`) so it runs in a fresh Colab runtime.
- Download the SEC files inside the notebook. Don't rely on files already on my machine. Use relative paths and a local `data/` cache folder so files aren't re-downloaded on every run.
- Send a descriptive `User-Agent` header with requests (e.g. `"Name your.email@example.com"`). The SEC blocks requests without one.
- Keep memory use within Colab's free tier: read only the needed columns from each file.
- Save the outputs as CSV in an `outputs/` folder: the clean firm-year table and the top-10 tables.
- Clear any error outputs before finishing, then run the notebook top to bottom once so every cell shows its output. Reviewers may read it on GitHub without running it.
- Include an "Open in Colab" badge in the README.

**Notebook layout:**

- Clear sections with markdown headers matching the assignment steps
- Functions for loading, cleaning and metrics instead of copy-pasted cells
- A config cell at the top (years, thresholds, file paths)
- Runs top to bottom from a fresh environment. Include `requirements.txt` and a README explaining how to run it.
- An "AI Usage" section describing how AI was used and how outputs were verified. Include this prompt.

Start with the exploration step only and wait for my review before continuing.
