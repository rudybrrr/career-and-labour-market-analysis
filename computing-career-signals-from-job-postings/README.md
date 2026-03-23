# Computing Career Signals from Job Postings

A cleaned job-postings analysis comparing computing and non-computing roles across pay, remote-work access, experience requirements, and posting demand.

## Problem Statement

Job seekers often compare careers using anecdotes or single salary numbers. This project asks a more useful question: how do computing-related roles compare with non-computing roles when viewed across multiple market signals at once, including salary position, work arrangement, experience expectations, and attention from job seekers.

## Datasets Used

The notebook builds a single master table from five source postings files:

- `postings1`: base job information
- `postings2`: salary information
- `postings3`: pay-period, salary, and views fields
- `postings4`: work-type, remote, experience, and currency fields
- `postings5`: alternative base table checked during source selection

The raw source files are not included in this public portfolio version.

## Workflow Overview

1. Inspect the five source files and choose a base table.
2. Keep only the fields needed for the research question and merge them on `job_id`.
3. Drop unusable salary rows and build a single salary feature from available salary fields.
4. Convert non-USD salaries to USD and clean unrealistic or extreme salary values.
5. Drop rows with missing `views` so demand comparisons are based on complete observations.
6. Engineer comparison-ready features and use them in the final visual analysis.

## Key Features Engineered

- `raw_salary`: uses `med_salary` where present, otherwise the midpoint of `min_salary` and `max_salary`
- `salary_usd`: normalised salary after currency conversion
- `salary_percentile`: pay-position measure computed within each pay period
- `role_category`: `Computing` vs `Non-computing`
- `work_arrangement`: `Remote allowed` vs `Onsite only`
- `experience_group`: simplified grouping of detailed experience labels into `Junior`, `Mid`, `Senior`, and `Unknown`

## Visual Analysis Approach

The notebook uses multiple chart types to answer different slices of the same question:

- boxplots and bar charts for salary comparisons
- a histogram for the internal distribution of computing salaries
- pie and clustered bar charts for work-arrangement differences
- stacked bars and a line chart for experience requirements and salary progression
- boxplots and a scatterplot for posting-demand patterns via `views`

## Main Findings

- Computing roles sit higher in the salary distribution than non-computing roles.
- Around `48.6%` of computing roles fall into the high-paying salary band, versus `22.5%` of non-computing roles.
- Remote-friendly roles are a minority overall, but computing roles show a larger remote share (`23.6%` vs `11.8%`).
- Computing roles skew more heavily toward mid-level positions and have a smaller junior share, suggesting a stronger experience barrier.
- Median posting views are slightly higher for computing roles (`6` vs `4`), indicating solid demand but also more competition around attractive roles.

## What The Project Demonstrates

- Multi-file source inspection and base-table selection
- Construction of a cleaned master table from messy postings data
- Salary normalisation without forcing weak annualisation assumptions
- Practical feature engineering for labour-market comparison
- Clear translation of job-postings data into career planning signals

## Files Included

- `computing-career-signals-from-job-postings.ipynb`
- `computing-career-signals-from-job-postings-presentation.pdf`

The notebook and presentation are included as portfolio artifacts. The raw source postings files are not bundled in this public repo.
