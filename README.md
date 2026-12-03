# Human activity and plant species distributions

This Data Science honors project tests whether predictors such as road proximity add more predictive value when only a few observations of a species are available. The project asks whether patterns learned from occurrence records also help predict where a species appears in later surveys.

## Planned experiment

1. Reserve a fixed set of later, labeled surveys for evaluation. Draw training samples from earlier records, varying the number of occurrences per species from 10 to 100 where records permit.
2. For each sample, fit two MaxEnt models using the same occurrences and background locations. Use climate predictors in the first model and add human-activity predictors in the second.
3. Evaluate both models on the same held-out surveys. Compare the change in predictive performance across training sizes to test whether the benefit is greatest when records are scarce.

## Data

The repository currently contains three GeoPlant / GeoLifeCLEF 2024 metadata files in `data/raw/geoplant/`. Model fitting and evaluation are planned.

| File | Contents |
| --- | --- |
| `GLC24-PO-metadata-train.csv` | Presence-only observations with anonymized species IDs |
| `GLC24-PA-metadata-train.csv` | Labeled presence–absence survey records, grouped by `surveyId` |
| `GLC24-PA-metadata-test.csv` | Test survey locations and metadata without species labels |

The planned temporal evaluation uses held-out records from the labeled data because the public test CSV omits species IDs. For download sources, column names, and details about the anonymized labels, see [data sources](docs/data_sources.md).
