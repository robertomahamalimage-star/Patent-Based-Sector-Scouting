# EV charging sector scouting with patent data

*An investment banking case study by Team 09 · Innovation Management, Politecnico di Torino · 2026/27*

**Where could a partner strengthen Toyota’s EV charging portfolio?** We analysed 54,274 patent families from the European Patent Office’s PATSTAT database and compared Toyota with 11 potential partners.

[Read the recommendation](outputs/step6/recommendation.md) · [Explore the results](outputs/results_summary.md) · [Reproduce the analysis](docs/reproduction.md)

## Why we chose Aulton over CATL

Of the [11 technologies we mapped](outputs/step6/client_technology_map.csv), **battery swapping** was the only one where patent activity grew faster than the sector and Toyota was underrepresented. Battery-swapping patent families grew from 677 in 2013–2017 to 4,330 in 2018–2022. Toyota held 67 of them in the second period, a 1.5% share.

For the Chinese market, we recommend that Toyota **partner with Aulton and take a minority stake**. Aulton brings the larger battery-swapping portfolio. CATL’s inventions score higher on predicted citation impact per family.

![Aulton and CATL are the only two candidates beyond the 50% battery-swapping threshold. Aulton has the larger portfolio, while CATL scores higher per family.](outputs/step6/02_candidate_fit.png)

We [shortlisted companies](outputs/step6/candidate_fit.csv) where battery swapping accounted for at least half of the EV charging families we could classify in 2021–2022.

| Candidate | Battery-swapping families | Share of mapped portfolio | Average model score |
|---|---:|---:|---:|
| Aulton | 317 of 329 | 96.4% | 85.9 |
| CATL | 87 of 171 | 50.9% | 96.0 |

The [selection rule](docs/step6_method_notes.md) weights the number of battery-swapping families by their average score. A score of 100 represents the average new family across the firms we scored. [Changing the rule](outputs/step6/choice_sensitivity.csv) to use the average score alone reverses the decision.

## How we evaluated the evidence

| Question | Approach | Evidence |
|---|---|---|
| Is the sector growing? | From 2010 to 2022, EV charging patent families grew **16.4% annually**, compared with **6.2%** for all patent families. | [Growth rates](outputs/step1/growth_by_base_year.csv) |
| Which firms stand out? | We combined established patent holders and emerging specialists, then ranked portfolios by volume, citations, grant success and geographic reach. | [Company comparison](outputs/step5/01_magic_quadrant.png) |
| Can early signals predict later citations? | We tested a gradient-boosted tree model on 25,979 families from 2016–2020. Average precision was **0.251**, against **0.175** for a random ranking. | [Backtest](outputs/step4/backtest_metrics.csv) |

<details>
<summary>View patent growth by family and by application</summary>

![Cumulative growth since 2010. EV charging outpaces overall patent activity on both measures through 2022.](outputs/step1/03_growth_vs_all_patents.png)

A family groups applications for the same invention. Counting families keeps filings in multiple countries from inflating the invention count. The shaded years are incomplete because of publication delays.

</details>

**What the numbers can tell us**

Reviewers judged [72 of 100 sampled families](validation/EV_charging_round2_three_way_final.xlsx) relevant to EV charging. In a separate check across 28 firms, the model’s rankings correlated weakly with later citation success ([Spearman ρ = 0.067](outputs/step4/firm_backtest_correlations.csv)). A deal would still require financial, legal and technical due diligence.

## Explore the project

- **Data** · [SQLAlchemy queries](src/patstat_queries.py), [data dictionary](data/DATA_DICTIONARY.md) and [200-family sample](data/sample/). The analysis covers 2000–2022, the complete years in this extract.
- **Python** · [Applicant name matching](src/harmonise.py), [pandas portfolio analysis](src/strategy.py), [scikit-learn models](src/05_future_score.py) and [Matplotlib figures](outputs/step6/).
- **Research** · [Market and policy context](docs/pest_table.md), [model validation](docs/step4_method_notes.md) and [partner selection criteria](config/recommendation.yaml).

## Run locally

The [offline tests](tests/) use a synthetic SQLite database. From the repository root, run these commands with Python 3.12 on macOS or Linux.

```bash
python3 -m venv ../scout-venv
source ../scout-venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

See the [local guide](docs/reproduction.md#local-checks) for Windows, SQLite compatibility and a short example that reproduces the shortlist from the saved tables.

**Full pipeline** · On the [EPO Technology Intelligence Platform](https://tip.epo.org/) with PATSTAT access, run `python run_all.py` from the repository root. The [pipeline guide](docs/reproduction.md#run-on-tip) covers extraction, scoring, validation and how to resume a run.
