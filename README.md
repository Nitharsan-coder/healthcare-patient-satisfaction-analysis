# Healthcare Data Analysis Using Power BI

## Project Overview

I developed this Power BI project to explore patient satisfaction
and hospital performance across the United States using HCAHPS
survey data from 2015 to 2023.

The main purpose of this project was to understand how hospitals
perform across different states, identify changes in patient
satisfaction over time and find areas where healthcare services
could be improved.

I created five interactive dashboard pages covering different
aspects of the healthcare dataset.

## Tools Used

- Microsoft Power BI
- Power Query
- DAX
- GitHub

## Dataset

The dataset consists of seven CSV files:

| File | Description |
|---|---|
| measures.csv | Healthcare performance measures |
| questions.csv | Patient survey questions |
| reports.csv | Reporting periods |
| national_results.csv | National-level survey results |
| state_results.csv | State-level survey results |
| responses.csv | Hospital survey participation |
| states.csv | State and regional information |

The analysis covers nine years, from 2015 to 2023.

## Data Cleaning and Preparation

Before developing the dashboards, I prepared the data by:

- Checking for missing values and duplicate records.
- Reviewing and correcting column data types.
- Handling unavailable survey response rates.
- Formatting percentage columns.
- Extracting the release year from reporting dates.
- Standardising survey completion categories.
- Creating calculated columns and measures where required.

One challenge I encountered was that the completed surveys
column contained both numerical values and text categories.
I created a calculated column to group these values into
four consistent categories for further analysis.

## Data Modelling

I connected the seven tables using common fields such as
Measure ID, Release Period and State.

One-to-many relationships were established between the
lookup tables and result tables to support filtering
and accurate calculations across the dashboards.

## DAX Functions Used

Throughout this project, I used several DAX functions
to calculate KPIs and perform comparative analysis.

- CALCULATE
- AVERAGE
- DISTINCTCOUNT
- COUNTROWS
- MAX and MIN
- FILTER
- TOPN
- VALUES
- CONCATENATEX
- SWITCH
- IF and ISBLANK
- REMOVEFILTERS

These functions were used for hospital rankings,
national benchmark comparisons, year-on-year changes
and survey participation analysis.

## Dashboard 1 - Executive Healthcare Overview

This dashboard provides an overall summary of hospital
performance, patient satisfaction and survey participation.

It includes key performance indicators, national hospital
ratings, state rankings and historical performance trends.

![Executive Overview](Dashboard_Screenshots/Executive_Overview.png)

## Dashboard 2 - Patient Satisfaction and Service Quality

This dashboard focuses on eight healthcare service categories,
including communication with doctors and nurses, staff
responsiveness, cleanliness, medicine communication,
discharge information, care transition and hospital quietness.

It helps identify which services perform well and which
require further improvement.

![Patient Satisfaction](Dashboard_Screenshots/Patient_Satisfaction.png)

## Dashboard 3 - State-wise Healthcare Performance

This dashboard compares hospital performance across
different states against the national benchmark.

It includes the highest and lowest performing states,
top and bottom 10 state rankings, historical comparisons
and a service quality heatmap.

![State Performance](Dashboard_Screenshots/State_Performance.png)

## Dashboard 4 - Hospital Survey Participation

This dashboard examines hospital participation,
survey completion categories and patient response rates.

It also compares hospital response rates across states
and identifies hospitals with the highest and lowest
average response rates.

![Survey Participation](Dashboard_Screenshots/Survey_Participation.png)

## Dashboard 5 - Historical Trends and Performance Improvement

This dashboard analyses changes in hospital ratings
and service quality between 2015 and 2023.

It includes year-on-year comparisons, changes in
state-level performance and hospital recommendation trends.

![Historical Trends](Dashboard_Screenshots/Historical_Trends.png)

## Key Findings

- The average national hospital rating was 72.22%
  across the reporting period.

- The national hospital rating declined from 72%
  in 2022 to 70% in 2023.

- Nebraska recorded the highest average hospital rating,
  while Washington, DC recorded the lowest.

- 21 state-level reporting regions performed above
  the national benchmark.

- Discharge information had a satisfaction score
  of approximately 86.67%.

- Care transition recorded a comparatively low
  satisfaction score of 52.56%.

- Communication about medicines declined by
  4 percentage points between 2015 and 2023.

- Doctor communication and staff responsiveness
  declined by 3 percentage points each.

- None of the eight analysed healthcare services
  recorded an improvement between 2015 and 2023.

- The average hospital survey response rate was
  approximately 26.61%.

- Survey response rates declined from around 31%
  in 2015 to approximately 22–23% in 2023.

## Business Recommendations

Based on the analysis, hospitals could focus on:

- Improving communication about medicines.
- Strengthening communication between doctors and patients.
- Improving staff responsiveness.
- Providing better support during care transitions.
- Encouraging more patients to participate in surveys.
- Investigating practices followed by high-performing states.
- Regularly monitoring patient satisfaction trends.

## Skills Developed

Working on this project helped me improve my understanding of:

- Data cleaning and transformation
- Relational data modelling
- DAX calculations
- KPI development
- Conditional formatting
- Interactive filters and slicers
- Dashboard design
- Time-series analysis
- Business insight generation

## Limitations

The analysis is based on historical survey results rather
than individual patient records.

Response rates and missing survey information should be
considered when interpreting the findings. Hospital ratings
also represent patient-reported experiences and should not
be treated as direct measures of clinical outcomes.

## Conclusion

This project gave me practical experience in working with
multiple interconnected datasets and building a complete
Power BI report from data preparation to visualisation.

It also helped me understand how raw healthcare data can
be converted into useful insights that support business
decisions and identify areas for improvement.

## Author

Nitharsan Ramesh

Data Analytics Portfolio Project
