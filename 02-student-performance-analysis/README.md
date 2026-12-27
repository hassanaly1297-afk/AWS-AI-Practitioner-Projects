# Student Academic Performance Analysis

AI-assisted exploratory data analysis completed on June 29, 2026 for the Udacity AWS AI Practitioner Challenge, under the course project **Analyzing Data Using AI with PartyRock**.

[Course completion certificate](https://www.udacity.com/certificate/e/790e021c-2d08-11f1-98b9-fb98dab89ba5) · [PartyRock Analyze Data](https://partyrock.aws/data)

## Overview and objectives

The project explored relationships between study habits, subjects, prior knowledge and academic performance. Its aim was to ask targeted analytical questions, compare groups and summarize findings in a downloadable table rather than build a predictive model or infer causal effects.

## Tools and technologies

- AWS PartyRock Analyze Data and Whiskers
- Natural-language analytical queries, descriptive statistics, group comparisons and correlation analysis
- CSV export

PartyRock's current [documentation](https://partyrock.aws/faq) describes SQL tool calls executed by DuckDB. The exact executed queries from the original project are not available; no custom Python or SQL implementation is represented as original work.

## Dataset documentation

The learner used a student-performance dataset, not the air-quality or body-measurement samples supplied by the course. Available references concern final scores, study hours per week, practice tests completed, subjects, prior knowledge, attendance and sleep. The raw file, source, license, sample size, full schema and missing-data treatment have not been recovered. Only the learner's aggregate output is preserved. No individual student records or third-party course datasets are included.

## Methodology

1. Upload the student-performance dataset to PartyRock Analyze Data.
2. Ask natural-language questions about averages, correlations and group comparisons.
3. Ask PartyRock to rank associations and generate a summary table.
4. Review and export the results as CSV.
5. Interpret the findings with appropriate limitations.

The learner reported comparing the output with the uploaded data in the original reflection. This portfolio checks the exported summary against that reflection; it does not independently reproduce the original computations.

## Reported results

| Metric | Reported value |
| --- | ---: |
| Overall mean final score (out of 100) | 82.29 |
| Study hours per week: correlation with final score | +0.7097 |
| Practice tests completed: correlation with final score | +0.5205 |
| Accounting: mean final score | 84.73 |
| Advanced knowledge level: mean final score | 84.43 |

The [original exported aggregate CSV](analysis-original.csv) is published unmodified as the historical record with the author's authorization. Its interpretation column includes some causal-sounding language: the correct interpretation here is association, not impact. The chart is a later visualization of the reported aggregate values, not an original PartyRock screenshot.

![Visualization of reported CSV results](figures/reported-results.png)

## Usage and reproducibility

Read the reported results table above and its accompanying chart. The historical [exported CSV](analysis-original.csv) contains five aggregate result rows and no student-level records. To reproduce the analysis in PartyRock, upload a lawfully obtained original dataset, document its source and schema, ask equivalent analytical questions and verify the generated query results independently. There is no live public analysis-session URL available. No raw dataset, original SQL, or independent recalculation is included.

## Reproduction checklist

```mermaid
flowchart TD
    A["Student-performance dataset (historical input)"] --> B["PartyRock Analyze Data"]
    B --> C["Natural-language analytical questions"]
    C --> D["Reported summary table"]
    D --> E["Historical aggregate CSV export"]
    E --> F["Documented aggregates and later chart"]
```

If the original dataset is recovered with permission, record its provenance, sample size, schema, missingness and duplicates before analysis. Use the following question templates as a **proposed reconstruction based on the learner's reflection**, not verbatim archived prompts:

1. What is the mean final score, and how many valid observations contribute?
2. How do study hours, practice tests, attendance and sleep relate to final scores? Report the correlation method and sample size for each pair.
3. How do mean final scores compare across subjects and prior-knowledge levels? Include group counts.
4. Export a summary table with the calculation methods and underlying counts.

Recalculate the descriptive statistics independently against the same records before asserting reproducibility. These checks have not been performed because the raw data are unavailable.

## Lessons learned

Specific analytical questions and structured tables make AI-generated summaries easier to review. Human verification of calculations, definitions, sample coverage and causal language remains essential.

## Limitations and next steps

- The supplied Udacity record shows the project passed on the first attempt on June 29, 2026; this is not an independent audit of the numerical results.
- The original dataset, sample size, correlation estimator, significance tests and executed SQL are unavailable.
- Associations do not establish causation; subgroup means may refer to overlapping groups.
- The findings describe the analyzed sample and should not be generalized.
- A future reproducibility extension would require recovering the original data, confirming redistribution permissions, and independently recalculating the results.

## Author and acknowledgments

**Hassan Ali Mohammed Aboelill**  
Teaching Assistant | Accounting & Auditing | Financial Engineering | Data Science & Financial Analytics

Completed as part of the Udacity AWS AI Practitioner Challenge using AWS PartyRock. The original CSV is the learner's aggregate exported artifact; publication is authorized by the author. The raw data source and redistribution license remain unconfirmed. No raw records, sample course datasets, or course material are redistributed. No blanket open-source or data license is asserted.
