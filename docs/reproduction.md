# Reproducing the EV charging analysis

[Project overview](../README.md) · [Results summary](../outputs/results_summary.md) · [Data dictionary](../data/DATA_DICTIONARY.md)

All commands start in the repository root. You can check the shortlist and run the test suite locally. To query the full patent database, use the [EPO Technology Intelligence Platform](https://tip.epo.org/) (TIP) with PATSTAT access.

## Local checks

Use Python 3.12 to match the recorded TIP environment. The pinned SciPy release requires Python 3.11 or newer. Keep the virtual environment outside the project because some tests copy the project into a temporary directory.

**macOS and Linux**

```bash
python3 -m venv ../scout-venv
source ../scout-venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3.12 -m venv ..\scout-venv
..\scout-venv\Scripts\Activate.ps1
```

**All platforms**

```bash
python -m pip install -r requirements.txt
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python run_all.py --list
python -m unittest discover -s tests -v
```

The [tests](../tests/) cover hand-calculated indicators, applicant name matching, screening rules and end-to-end runs on a synthetic PATSTAT schema. One test shuffles the cached tables and verifies that the scores and ranks stay the same.

If Step 4 reports `parser stack overflow`, check the SQLite version printed above. The query works with SQLite 3.53.1. Versions 3.37 and 3.45 have a fixed parser stack that can overflow on this query. Use a Python build linked to a newer SQLite release.

### Compare the two finalists

Run this in Python from the repository root after installing the dependencies. It reads the [saved candidate table](../outputs/step6/candidate_fit.csv) and reproduces the two rankings without a database connection.

```python
import pandas as pd

firms = pd.read_csv("outputs/step6/candidate_fit.csv").set_index("firm")
finalists = firms.loc[firms["fit"] >= 0.50]
weighted = finalists["gap_families"] * finalists["gap_quality"] / 100
print("Weighted portfolio size", weighted.idxmax())
print("Average score per family", finalists["gap_quality"].idxmax())
```

The first ranking selects **AULTON** and the second selects **CATL**. The [sensitivity table](../outputs/step6/choice_sensitivity.csv) also tests other thresholds and definitions of Toyota’s gap.

To rebuild just the [results summary](../outputs/results_summary.md) from the committed tables and manifests, run `python src/08_results_summary.py`. This replaces `outputs/results_summary.md`. The [200-family sample](../data/sample/) illustrates the extract schemas. Full scoring needs the complete extracts.

## Run on TIP

1. Open JupyterLab on TIP, then clone the repository or upload and extract a ZIP of the project.
2. Open a terminal in the folder containing `run_all.py`. TIP supplies the `epo-tipdata` client separately from [requirements.txt](../requirements.txt).
3. Check [sector.yaml](../config/sector.yaml). The recorded run uses `PROD`. Run the following command to regenerate the outputs, summary and tests.

```bash
python run_all.py
```

Allow about 25 minutes for the recorded configuration. The runner writes [logs](../outputs/logs/) for each stage and a combined `run_all.log`. It stops on the first failure. A full run replaces generated files, including figures and CSVs. Save any local work first.

| Command | Purpose |
|---|---|
| `python run_all.py --list` | Preview the execution order without running the steps. |
| `python run_all.py --from 04_score` | Resume at the present score after completing both extracts. |
| `python run_all.py --only landscape` | Run just the landscape analysis with the existing Step 0 outputs. |
| `python run_all.py --skip-tests` | Regenerate the analysis without the final test suite. |
| `python run_all.py --validation-sample 100` | Include a new sample for manual review in Step 0. |
| `python run_all.py --validation-file <filename>` | Include a precision report for an already labelled file in `outputs/step0/`. |

### Run individual stages

Step 3 needs the first filing office from the Step 4 extract. Run both extracts before scoring.

```bash
# Step 0 · collect and clean patent data
python src/01_extract.py
python src/02_clean.py

# Steps 1–2 · sector growth, competition and market context
python src/landscape.py

# Steps 3–4 · extract, score and check for filing-office effects
python src/04_present_score.py extract
python src/05_future_score.py extract
python src/04_present_score.py score
python src/05_future_score.py score
python src/05_future_score.py fairness

# Steps 5–6 · compare companies and recommend a deal
python src/06_magic_quadrant.py
python src/07_recommendation.py
python src/08_results_summary.py
python -m unittest discover -s tests -v
```

`02_clean.py` records the installed package versions in [requirements-tip.txt](../requirements-tip.txt). The extracts for Steps 3 and 4 go into `outputs/step3/cache/` and `outputs/step4/cache/`. With the earlier outputs and caches in place, the scoring, fairness, quadrant and recommendation stages can run without the database.

The pipeline records SHA-256 hashes of input files in its manifests. If a check fails, rerun the affected upstream stage before resuming. Changing `config/sector.yaml`, including `screen_top_n`, invalidates the extracts and requires a full run. Keep the code, settings and outputs from the same run together.

### Stage reference

| Stage | Method | Main outputs | What to check |
|---|---|---|---|
| 0 · Extract and clean | [Query](../src/patstat_queries.py) and [name matching](HARMONISATION_CHECK.md) | [Family counts](../outputs/step0/sector_size.csv), [top applicants](../outputs/step0/applicants_top30.csv), [name merges](../outputs/step0/applicant_name_merges.csv) | Review merged names and inventor exclusions in the [cleaning log](../outputs/logs/02_clean.log). |
| 1 · Landscape | [Data and sector definitions](step1_2_method_notes.md) | [Growth](../outputs/step1/growth_by_base_year.csv), [technology mix](../outputs/step1/cpc_subclass_shares.csv), [countries](../outputs/step1/country_shares_imputed.csv) | Separate incomplete years and flag imputed countries. |
| 2 · Screening | [Competition](../outputs/step2/READING_GUIDE.md) and [market context](pest_table.md) | [Firm selection](../outputs/step2/q4_player_screening.csv), [screening sensitivity](../outputs/step2/q4_screening_sensitivity.csv) | Look for the reason each firm qualified. |
| 3 · Present score | [Portfolio indicators](step3_method_notes.md) | [Scores](../outputs/step3/present_score.csv), [robustness](../outputs/step3/robustness_correlations.csv) | Review rank correlations below 0.8 and the effect of self-citations. |
| 4 · Future score | [Model selection](step4_method_notes.md) | [Signals](../outputs/step4/signal_set_choice.csv), [backtest](../outputs/step4/backtest_metrics.csv), [scores](../outputs/step4/future_score.csv) | Compare with baselines [by office](../outputs/step4/metrics_by_first_office.csv) and inspect [alternative citation rules](../outputs/step4/fairness/). |
| 5 · Quadrant | [Classification](step5_method_notes.md) | [Chart](../outputs/step5/01_magic_quadrant.png), [groups](../outputs/step5/magic_quadrant.csv) | Check borderline firms and stability across scenarios. |
| 6 · Recommendation | [Partner selection](step6_method_notes.md) | [Technology map](../outputs/step6/client_technology_map.csv), [profiles](../outputs/step6/target_profiles.csv), [recommendation](../outputs/step6/recommendation.md) | Check how thresholds change the choice and verify the qualitative evidence. |

If the shortlist changes, confirm that the firms in `acquirable` in [magic_quadrant.yaml](../config/magic_quadrant.yaml) still qualify. If the recommendation changes, review `organization`, `qualitative_risks`, `client_context` and `alternatives` in [recommendation.yaml](../config/recommendation.yaml). Step 6 computes the quantitative comparisons.

### Files to keep

[Outputs](../outputs/) contain the recorded figures, summary tables, logs and manifests. The [ignore rules](../.gitignore) exclude full extracts, caches and several row-level tables from Git. To regenerate the sample after extraction, run `python src/make_sample.py` (200 families, seed 42).

To download the results from TIP without the cache directories, run `zip -r results.zip outputs -x "*/cache/*"` and download the archive from JupyterLab. This archive can still include row-level tables that Git ignores. Check the contents and redistribution rights before sharing.

## Query validation

Three reviewers classified two sets of 100 patent families as core, supporting or irrelevant. The team resolved disagreements manually. The [first round](../validation/EV_charging_round1_three_way_comparison.xlsx) on TEST yielded 67% precision before exclusions. The [second round](../validation/EV_charging_round2_three_way_final.xlsx) on PROD yielded 72% after exclusions (95% Wilson interval 63–80%, pairwise Cohen’s κ 0.61–0.72). The second workbook records the agreed labels in `Final label`.

To review a new random sample, run `python src/01_extract.py --validation-sample 100` on TIP. Open `outputs/step0/validation_sample_<env>_<date>.xlsx`, fill in `relevance` with 1 or 0, save the file, then run `python src/01b_validation_report.py <filename>` with the filename only. The report in `outputs/step0/validation_report.csv` gives precision overall and by query block. The draw is unseeded, so it will differ from the committed workbooks.

### Keyword selection

The [TIP notebook](../validation/keyword_selection/keywords_search.ipynb) runs separately on PATSTAT PROD from its own directory. It compares ten search terms and 16 alternatives against the patent classification codes (CPC). The [notebook outputs](../validation/keyword_selection/outputs/) include the incremental counts, vocabulary ranked by TF-IDF from 472 English abstracts in a seeded sample of 500 families, SQL and settings.

The 13 December 2026 run returned 78,520 families for the combined query. The two SQL files, `query_comparison.csv` and `run_settings.json` were reconstructed from the saved notebook code and results. The [data dictionary](../data/DATA_DICTIONARY.md) documents the separate analysis extracts and their time windows.

## Analysis decisions

### Sector and applicants

- The [query](../src/patstat_queries.py) selects patents of invention by CPC codes B60L 53 and B60L 55/00 or title and abstract keywords. It excludes ships and aircraft (B63, B64). The wind turbine exclusion (F03D) applies only to keyword matches outside the CPC block.
- A DOCDB family groups applications for the same invention. We date each family by its earliest priority year and exclude 2023–2025 from trend comparisons because of publication delays. Technology breadth excludes Y tags and indexing codes.
- When another applicant exists, we drop applicants who also appear as inventors on that application. Individual sole applicants stay. We harmonise PATSTAT names, group renamed firms and majority-owned subsidiaries, and keep joint ventures separate. Kia and Hyundai Motor count as one group from screening onward.
- For families with no applicant country, we use the first filing office as a proxy where possible. EP and WO alone leave the country unknown. Compare the [observed](../outputs/step1/country_shares.csv) and [imputed](../outputs/step1/country_shares_imputed.csv) shares.

### Screening and present strength

The [screen](../outputs/step2/q4_player_screening.csv) takes six established companies by family count in 2012–2019 and six emerging companies by share gain between 2013–2017 and 2018–2022. Emerging companies must specialise in a subfield growing faster than the sector. Both lists require at least ten families in 2018–2022 and activity in 2020–2022. We merge overlapping firms and add Toyota separately as the benchmark.

The [present score](step3_method_notes.md) combines ranks using reciprocal rank fusion. Citation influence and geographic reach each carry 30% weight. Patent volume and grant success each carry 20%. We compare three-year citations within priority year and first filing office, grant success within year, and reach by offices per family. Firms with fewer than ten families in 2012–2019 receive only a future score.

### Future citation impact

The [model](../src/05_future_score.py) ranks patent families by how likely they are to receive high citation counts within three years. A family qualifies if its citation count exceeds the 80th percentile for its priority year and first filing office. Ties affect the observed fraction. The [method notes](step4_method_notes.md) explain publication cutoffs, how international filings enter the features, and how the analysis avoids using later grants as early signals.

| Priority years | Role |
|---|---|
| 2000–2007 | History of technology combinations and subfields |
| 2008–2015 | Training, with 2013–2015 reserved for validation during model selection |
| 2016–2020 | Held-out comparison with baselines, including a separate check using only training labels available before testing |
| 2021–2022 | Scoring the latest complete cohorts |

Validation selected scikit-learn’s `HistGradientBoostingClassifier` with the base signals. Balanced class weights yield relative scores rather than calibrated probabilities. We average each firm’s newest family scores. The 90% bootstrap band reflects family sampling variability only. A new extract can change the order of resampled families and shift the band slightly even when ranks remain the same.

For firm-level checks we expand the two screening lists to 15 places each before merging. See [aggregation choices](../outputs/step4/aggregation_choice.csv), [small-sample sensitivity](../outputs/step4/firm_check_subsets.csv) and the [comparison by first filing office](../outputs/step4/fairness/winners_by_first_office.csv).

### Partner selection

We map 43 CPC subgroups to 11 technology areas. An area qualifies as a gap if Toyota’s share of its families is below Toyota’s overall sector share in 2018–2022 and the area grew faster than the sector between the two five-year windows.

The [quadrant](step5_method_notes.md) divides candidates at the median present and future scores, excludes Toyota from the cutoffs and checks group stability across 51 scoring variants. Group membership, feasibility and the strategic role of the technology guide the proposed deal.

The [recommendation](step6_method_notes.md) compares eligible candidates by weighted portfolio size. It also examines portfolio overlap, patent protection across countries and public evidence about the firms. The [combined portfolio scenario](../outputs/step6/01_client_map_as_is_to_be.png) illustrates potential access to technology. An alliance would require negotiation over licensing and ownership.

## Market and policy sources

The [source manifest](../data/external_sources_manifest.json) records exact SHA-256 checksums. The [Git attributes](../.gitattributes) preserve the required line endings on checkout. For an existing clone with a checksum failure, check for local edits and compare with a fresh clone before using the data.

| Evidence | Local sources | Coverage |
|---|---|---|
| EV market and charging infrastructure | [IEA country data](../data/external/EV%20data%20by%20country%202026.xlsx) | History through 2025, projections kept separate |
| Public spending commitments | [IEA tracker](../data/external/iea_spending/) and [workbook](../data/external/IEA_Government_Energy_Spending.xlsx) | Allocations from the September 2024 update |
| Electricity prices | [Eurostat](../data/external/Eurostat_nrg_pc_205.xlsx) | Non-household prices, band IC, excluding VAT, 2021 H2 to 2026 H1 |
| Social attitudes | [Survey sources](../data/external/social/) and [workbook](../data/external/Social_PEST_Time_Series.xlsx) | 42 observations from Pew (USA, 2021–2026) and DfT/Ipsos (England, 2021–2023) |
| Policy | [European Commission snapshot](../data/external/online_sources/EC_AFIR/) | EU Alternative Fuels Infrastructure Regulation |
