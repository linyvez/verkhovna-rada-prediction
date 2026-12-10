# Verkhovna Rada vote prediction

**Will a vote in the Ukrainian parliament pass?** A Databricks lakehouse over 44,600 plenary votes and 18.6 million deputy votes (2014–2026), with a Spark ML model that predicts the outcome using only information available before the vote.

![Databricks](https://img.shields.io/badge/Databricks-Free_Edition-FF3621?logo=databricks&logoColor=white)
![Spark](https://img.shields.io/badge/Apache_Spark-ML-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-medallion-00ADD4)
![MLflow](https://img.shields.io/badge/MLflow-Unity_Catalog-0194E2?logo=mlflow&logoColor=white)

## Key results

| Model | Test data | F1 (passed) | Accuracy |
|---|---|---|---|
| Always "failed" | all IX | 0.00 | 0.48 |
| Simple rules | all IX | 0.77 | 0.79 |
| **Champion** (trained on VIII only) | **all IX** | **0.84** | **0.84** |
| Champion | late IX (from Jun 2025) | 0.76 | 0.69 |
| **Challenger** (retrained on early IX) | late IX (from Jun 2025) | **0.83** | **0.78** |

- A model trained only on the VIII convocation predicts **84%** of IX votes correctly.
- In 2025–2026 the Rada changed its behaviour and the old model began to over-predict passes. Retraining on early IX restores F1 from 0.76 to 0.83.
- Most of the signal comes from the vote type (final vote, first reading, amendment) and the pass rate of the previous five sitting days. The title text adds a smaller part on top.

## Architecture

```mermaid
flowchart LR
    A["data.rada.gov.ua<br/>TSV · JSON · ZIP"] --> B["Bronze<br/>raw files as-is"]
    B --> C["Silver<br/>typed · deduplicated<br/>VIII/IX IDs unified"]
    C --> D["Gold<br/>analytics · ML features"]
    D --> E["ML model<br/>Spark ML + MLflow"]
    D --> F["AI/BI Dashboard"]
    D --> G["Genie Space"]
    E --> H["gold_ml_predictions"]
    H --> F
    H --> G
```

One parameterised ETL notebook (`convocation = 8 | 9`) builds every layer. Invalid rows go to quarantine tables, and data-quality metrics are logged per run.

## Data

Open data of the Verkhovna Rada ([data.rada.gov.ua](https://data.rada.gov.ua)), convocations VIII (2014–2019) and IX (2019–2026).

| File | Content |
|---|---|
| `plenary_vote_results-skl{8,9}.tsv` | one row per vote: totals and packed roll call (`id_mp:faction:result`) |
| `chron-json-{8,9}.zip` | one JSON per sitting day with vote titles (`name_event`) |
| `mps{8,9}.json` | deputies |
| `factions{8,9}.json` | factions and groups |

Upload these files to the Unity Catalog Volume `/Volumes/workspace/rada/raw_data/skl{8,9}/`.

## Notebooks

| Notebook | What it does |
|---|---|
| [`EDA`](notebooks/EDA.ipynb) | data profile, quality issues, leakage review, rules for the pipeline |
| [`ETL_pipeline`](notebooks/ETL_pipeline.ipynb) | bronze → silver → gold for one convocation |
| [`ML_model`](notebooks/ML_model.ipynb) | 6 models + 2 baselines, champion / challenger in MLflow, predictions to gold |
| [`Dashboard`](notebooks/Dashboard.ipynb) | creates the AI/BI dashboard through the Lakeview API |
| [`Genie`](notebooks/Genie.ipynb) | creates the Genie Space with instructions and example SQL |

## How to run

1. Upload the raw files to the Volume (see [Data](#data)).
2. Import the notebooks into one workspace folder. Name the ETL notebook `rada_plenary_votes_etl`, because the other notebooks call it by this name.
3. Run `rada_plenary_votes_etl` with `convocation = 8`, then with `convocation = 9`. As an alternative, run `ML_model`, which starts the ETL for any missing convocation.
4. Run `ML_model`.
5. Run `Dashboard` and `Genie`. Both need a SQL warehouse (widget `warehouse_id`).

Everything runs on Databricks Free Edition (serverless compute).

## ML in short

- **Target:** `passed` (1 = the vote passed).
- **Features:** vote title (TF-IDF of words and word pairs, with deputy surnames and bill numbers removed), vote-type flags, day of week, and pass and attendance rates of the previous sitting days.
- **No leakage:** vote totals, presence and same-day counts are never used.
- **Split:** whole sitting days. Random days of VIII for model choice, all of IX as unseen data.
- **Models compared:** logistic regression (text only and text + context), gradient boosted trees, random forest, naive Bayes, linear SVM, simple rules and "always failed".
- **Selected model:** logistic regression on text + context, chosen by F1 on VIII validation.
- **MLflow:** every run is logged. The model is registered in Unity Catalog as `rada_vote_pass_model` with the aliases `@champion` and `@challenger`.

## Data quality findings

- VIII IDs carry a `08` suffix and IX IDs do not. Both are normalised in silver.
- 5,033 VIII votes have no `voting_result`. Their outcome is restored from vote totals where the rules allow it.
- 1,226 VIII roll-call entries have 4 fields instead of 3, and a naive parser fails on them.
- One IX day file (`23122021.json`) is encoded in cp1251 instead of UTF-8.
- The join of votes to titles is 100% for both convocations.

## Limitations

- A vote title is a weak signal, because outcomes also depend on politics.
- Votes with 150–225 "for" and no recorded result are excluded.
- Late VIII is dominated by marathon days of amendments, which makes the data distribution uneven.

---

*Final project for the course "Big Data Processing Technologies", UCU, 2026.*
