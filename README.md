# Career and Labour-Market Analysis

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rudhresh_R-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rudhresh-r/)
[![GitHub](https://img.shields.io/badge/GitHub-rudybrrr-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rudybrrr)

A curated portfolio repository pairing job-postings analysis with graduate and labour-market synthesis to examine pay, employability, flexibility, demand, and downside risk.

## Overview

This repository brings together two related analysis projects focused on career planning and labour-market interpretation. One project looks outward at employer-side signals in job postings: salary ranges, work arrangements, experience requirements, and posting demand. The other looks across graduate outcomes and labour-market context: employability, pay, labour-demand stability, and retrenchment pressure over time.

Taken together, they form a more complete view of early-career decision-making than either project would on its own.

## Why These 2 Projects Belong Together

- They ask adjacent questions about career quality from different angles.
- The job-postings project focuses on role-level market signals from employers.
- The graduate outcomes project focuses on longer-horizon outcome and stability signals across fields of study.
- Both rely on non-trivial cleaning, feature engineering, grouping logic, and visual interpretation rather than just descriptive tables.
- Both are designed to turn messy source data into decision-useful comparisons.

## Project Overview

### Graduate Outcomes and Labour-Market Stability

A cross-dataset analysis of Singapore graduate outcomes that combines graduate employment data with Ministry of Manpower employment and retrenchment series. The notebook compares employability, pay, labour-demand stability, and job-security pressure across five focal groups: `law`, `computing & data`, `healthcare`, `education`, and `engineering`.

The project is strongest in its harmonisation layer: explicit field mapping, anomaly handling, transparent proxy linking across datasets, and a final synthesis that shows trade-offs instead of forcing a single winner.

See [graduate-outcomes-and-labour-market-stability](./graduate-outcomes-and-labour-market-stability/README.md).

### Computing Career Signals from Job Postings

A job-postings analysis project comparing computing and non-computing roles using a cleaned master table assembled from multiple source files. The project focuses on salary position, remote-work availability, experience expectations, and posting demand.

The analysis shows how role classification, salary normalisation, and carefully chosen comparative visuals can turn raw postings data into practical career signals.

See [computing-career-signals-from-job-postings](./computing-career-signals-from-job-postings/README.md).

## Repo Structure

```text
.
|-- README.md
|-- computing-career-signals-from-job-postings/
|   |-- README.md
|   |-- computing-career-signals-from-job-postings.ipynb
|   `-- computing-career-signals-from-job-postings-presentation.pdf
|-- graduate-outcomes-and-labour-market-stability/
|   |-- README.md
|   |-- graduate-outcomes-and-labour-market-stability.ipynb
|   `-- graduate-outcomes-and-labour-market-stability-presentation.pdf
|-- pdas-case-study-content.md
|-- pdas-case-study-data.json
`-- pdas-audit.md
```

## Shared Methods and Tools

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- CSV-based source data cleaning and merging
- Rule-based grouping and feature engineering
- Comparative visual analysis

## Why This Repo Is Portfolio-Worthy

- It presents a coherent body of analysis work rather than disconnected exercises.
- It covers both employer-facing signals and graduate/labour-market outcome signals.
- It shows data cleaning, restructuring, grouping, and synthesis work clearly.
- It avoids simplistic ranking and instead surfaces trade-offs between upside, flexibility, experience barriers, demand, stability, and retrenchment risk.

## Notes on Supporting Materials

- Each subproject includes its notebook and a supporting presentation PDF.
- The graduate outcomes subproject also includes a small automation story via a UiPath workflow documented in the presentation.
- The UiPath zip/project files are intentionally not included.
- The notebooks are included as portfolio review artifacts, not as public rerun packages.

## Limitations / Scope

- Raw source datasets are not fully included in this public repository.
- The notebooks should be read as display artifacts rather than reproducible public workflows.
- The graduate outcomes project relies on transparent proxy mapping between fields of study, occupations, and industries.
- The job-postings project uses rule-based title classification and focuses on rows with usable salary and view data after cleaning.
