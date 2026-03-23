# Graduate Outcomes and Labour-Market Stability

A cross-dataset analysis of Singapore graduate outcomes that links employability and pay to labour-demand stability and retrenchment pressure over time.

## Problem Statement

Graduate outcomes are often reduced to one latest-year salary or employment table. This project asks a broader question: which fields look strongest once early-career outcomes are interpreted together with labour-market stability and job-security signals. The result is a more realistic comparison of upside, employability quality, and downside risk.

## Datasets Used

- `Graduate Employment Survey (GES)`: graduate employability and salary outcomes
- `MOM resident employment by detailed occupation and sex`: used to derive labour-demand stability signals
- `MOM incidence of retrenchment by industry level 2`: used as a job-security and displacement-pressure signal

The public repo does not include the raw source datasets. The notebook is included for review and display rather than as a rerunnable public package.

## Workflow Overview

1. Merge the two-part GES extract and remove duplicated and empty columns.
2. Convert outcome metrics to numeric, handle placeholder values, and drop unusable records.
3. Detect and remove a 2012 salary scaling anomaly.
4. Standardise text fields and engineer a reusable `industry_group` feature.
5. Clean occupation labels from the MOM employment data and engineer year-on-year growth plus volatility features.
6. Clean retrenchment incidence data and filter it into the industry-level view used for synthesis.
7. Build transparent mappings across GES fields, MOM occupations, and retrenchment industries.
8. Harmonise the final comparison window to `2013-2022` and produce the cross-dataset visual synthesis.

## Cross-Dataset Synthesis

The notebook carries five focal groups through the final analysis: `law`, `computing & data`, `healthcare`, `education`, and `engineering`.

It combines:

- graduate outcomes from GES
- employment-growth and volatility signals from MOM occupation data
- retrenchment pressure from MOM industry data

That synthesis is the main value of the project. It shows that strong pay or employability does not automatically imply stable demand or lower downside risk.

## Main Findings

- No single field dominates every pillar.
- `Law` is the clearest pay leader.
- `Healthcare` is strongest on FT-permanent employability quality and appears most defensive on stability.
- `Computing & Data` shows the strongest wage-growth momentum and the clearest 2022 pay-employability compromise, but is more mixed in the final integrated synthesis.
- `Education` is highly employable, but weaker on the downside-risk pillars.
- `Engineering` is the weakest combined profile within the five-group comparison.

## Automation / RPA Extension

The supporting presentation documents a small UiPath workflow around the graduate outcomes analysis. Based on the slides, it:

- downloads the MOM ZIP files
- validates and extracts them
- selects the required CSVs
- runs a Python reporting step
- emails a summary with the final synthesis output
- performs cleanup and logging

The automation is a supporting extension only. The UiPath zip/project files are intentionally not included in this repository.

## What The Project Demonstrates

- Evidence-based dataset cleaning and anomaly handling
- Explicit field grouping and cross-dataset mapping
- Use of supporting labour-market context rather than single-table ranking
- Multi-pillar interpretation across outcomes, stability, and retrenchment risk

## Files Included

- `graduate-outcomes-and-labour-market-stability.ipynb`
- `graduate-outcomes-and-labour-market-stability-presentation.pdf`

The notebook and presentation are included as portfolio artifacts. Raw source datasets and UiPath project files are not bundled in this public repo.
