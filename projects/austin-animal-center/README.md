# Austin Animal Center: Data Reconciliation and Predictive Analytics

[Back to portfolio](../../README.md)

**Context:** STOR 320, Methods of Data Science · UNC Chapel Hill · Fall 2026  
**Tools:** R, Excel, R Markdown  
**Status:** Completed team coursework  
**My contributions:** Research design, data sourcing and reconciliation, data-quality investigation, exploratory analysis, predictive modeling, statistical interpretation, and research communication

## Project overview

Shelters need to make decisions about adoption outreach, capacity, staffing, and the allocation of care. Our team investigated how informative intake records are for two distinct outcomes at Austin Animal Center:

1. How well do animal characteristics and intake factors predict adoption, and does allowing age patterns to differ between cats and dogs improve prediction?
2. Among adopted cats and dogs, how are age, animal family, and intake source associated with the length of stay before adoption, after accounting for sex and prior spay/neuter status?

## My contribution

I contributed throughout the project, from developing the initial research questions and identifying suitable datasets to analyzing the results and shaping the final research products. In addition to my formal role as the team's Interpreter, I took ownership of the exploratory-analysis milestone and the adoption-prediction workstream.

| Stage | My work |
| --- | --- |
| Research design and data sourcing | Helped define the team's research direction, identify complementary intake and outcome datasets, and develop questions about adoption likelihood and length of stay |
| Data integration and quality | Investigated recurring animal identifiers, evaluated composite matching keys using animal ID and intake timestamp, reconciled the datasets, and examined unmatched records and inconsistent values |
| Exploratory analysis and leadership | Directed the exploratory-analysis milestone; assessed differences in outcomes across age groups, intake sources, and animal families, prepared figures and tables, and developed follow-up questions and a modeling plan for discussion with the instructor |
| Predictive analytics | Took responsibility for the adoption-prediction analysis in R, comparing three ridge-penalized logistic regression specifications with a baseline, using grouped five-fold cross-validation and held-out testing; examined whether distinct age patterns improved prediction |
| Interpretation and final deliverables | Evaluated model performance and uncertainty, translated findings into practical implications, reviewed the team's analysis of waiting times, and contributed to the final paper and presentation, including the data description, framing, limitations, and conclusions |

## Data and methodological decisions

- **Initial reconciliation:** The preliminary outcomes export contained 17,380 rows. Matching on both animal ID and intake date/time rather than ID alone yielded 16,331 exact matches (94.0%). Of 1,049 unmatched outcomes, 921 had intake dates before the intake export began; the remaining 128 required further investigation. This prevented repeat shelter visits from being incorrectly treated as the same episode.
- **Data-quality checks:** Examined missing birth dates, negative calculated ages, sparse health-condition fields, inconsistent categories, and predictors unavailable at intake. These checks informed feature construction and the modeling scope.
- **Final analysis:** The later combined sample contained 17,551 matched cat and dog outcome records, 17,512 distinct intake episodes, and 16,809 animals. Adoption models used animal-level partitioning to keep repeated records from the same animal out of both training and test sets.

## Findings

| Analysis | Result |
| --- | --- |
| Adoption prediction (my workstream) | The selected model achieved 68.6% held-out test accuracy versus a 52.4% benchmark, with an AUC of 0.742. Grouped cross-validation and bootstrap comparisons assessed the predictive value of the additional age-by-family complexity. |
| Length of stay (team workstream) | Multiple linear regression on log(days + 1) produced only a modest improvement in held-out mean absolute error: 25.39 vs. 25.77 days for the median benchmark. |

Age was informative for adoption prediction, but the incremental predictive benefit of family-specific age patterns was uncertain. Intake characteristics alone provided limited information about individual waiting times. The findings identify potentially useful signals for resource planning and adoption outreach, while showing where additional evidence is needed.

The analysis describes recorded outcomes at one shelter and does not establish causal relationships. It does not include animals without recorded outcomes, and deployment would require further validation.

## Project materials

The completed team report and presentation are not published here. This page summarizes the project's approach, findings, and my individual contributions.
