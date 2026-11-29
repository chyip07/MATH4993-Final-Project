# MATH4993 Final Project

Repository for the MATH4993 final project at HKUST.

## Proposal website

[Open the deployed website](https://109.123.229.242/math4993/).
The [website source](sites/project-directions/) includes English and Traditional
Chinese views (English by default), data graphics, an eight-slide presentation,
and suggested three-person work plans for all five proposals. Meeting notes
are saved in the visitor's browser and can be exported with the selected plan.

The website is the proposal-stage presentation. For the subsequent wind
autocorrelation finding and revised scope assessment, use the diagnostic below
and the updated dataset shortlist.

## Wind dependence diagnostic

The first dataset has strong serial dependence even after fitting the proposed
direction-only Gamma model. Read the
[findings, methods and project implications](analysis/wind_autocorrelation.md).

Reproduce the diagnostic using base R:

```sh
Rscript scripts/check_wind_autocorrelation.R
```

## Dataset shortlist

Five downloaded alternatives, selection rationale, suggested models, data dictionaries,
and limitations are in [data/candidates/README.md](data/candidates/README.md).

The five numbered CSVs are ready to read in R or Python. The original source files
and documentation are retained under `data/candidates/raw/`.

Rebuild and validate the CSV exports from the project root:

```sh
Rscript scripts/prepare_candidate_data.R
```
