# UK Occupational Earnings and Compensation Benchmarking Analysis | 2026

## Project Overview

An end-to-end data analytics and business intelligence project investigating occupational earnings, compensation benchmarks, earnings disparities and working hours across the United Kingdom using provisional 2026 Annual Survey of Hours and Earnings (ASHE) data published by the Office for National Statistics (ONS).

The project combines automated data processing and statistical analysis using Python with interactive business intelligence reporting using Microsoft Power BI and DAX.

The analysis provides commercially relevant insights to support compensation planning, recruitment, workforce budgeting, employment policy and strategic decision-making.

## Business Objectives

- Establish national and occupation-specific compensation benchmarks.
- Identify occupational earnings disparities.
- Analyse annual earnings growth.
- Compare earnings across gender and employment types.
- Examine relationships between earnings and paid working hours.
- Evaluate compensation across selected business, data and technology occupations.
- Assess data availability, completeness and analytical limitations.
- Develop interactive reporting to support business decision-making.

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Automated data processing and analytical workflows |
| Pandas | Data cleaning, transformation, integration and analysis |
| NumPy | Numerical and statistical operations |
| Matplotlib | Statistical visualisation |
| Jupyter Notebook | Analytical development and documentation |
| Microsoft Excel | Source data format and initial exploration |
| Microsoft Power BI | Interactive reporting and business intelligence |
| Power Query | Data preparation and transformation |
| DAX | Analytical measures, KPIs and benchmark calculations |
| GitHub | Version control and project documentation |

## Dataset

**Source:** Office for National Statistics (ONS)  
**Survey:** Annual Survey of Hours and Earnings (ASHE)  
**Classification:** Standard Occupational Classification (SOC 2020)  
**Geographical Coverage:** United Kingdom  
**Reference Year:** 2026 (Provisional)

[ONS ASHE Table 14 — Occupational Earnings Data](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/datasets/occupation4digitsoc2010ashetable14)

The analysis integrates four primary datasets:

- Gross annual earnings
- Gross hourly earnings
- Gross weekly earnings
- Total paid working hours

## End-to-End Analytical Workflow

```mermaid
flowchart TD
    A[ONS ASHE 2026 Source Data] --> B[Python and Pandas]
    B --> C[Data Cleaning and Transformation]
    C --> D[Data Validation and Integration]
    D --> E[Exploratory and Statistical Analysis]
    E --> F[Seven Reusable Analytical CSV Datasets]
    F --> G[Power Query and Data Modelling]
    G --> H[DAX Measures and KPIs]
    H --> I[Interactive Power BI Report]
    I --> J[Business Insights and Decision Support]
```

## Analytical Methodology

1. Data import and initial exploration.
2. Data cleaning and transformation.
3. Automated data processing using reusable functions.
4. Data validation and integration.
5. Exploratory data analysis.
6. Descriptive statistics and distribution analysis.
7. National compensation benchmarking.
8. Annual earnings growth analysis.
9. Correlation analysis.
10. Gender and employment-type earnings comparisons.
11. Business, data and technology occupational benchmarking.
12. Analytical dataset export and business recommendations.
13. Power BI data preparation and modelling.
14. DAX measure development and KPI calculations.
15. Interactive report development and visualisation.
16. Report validation, quality assurance and documentation.

## Key Findings

| Metric | Result |
|---|---:|
| Occupational records integrated | 551 |
| Detailed occupational groups analysed | 412 |
| National median annual earnings | £34,229.10 |
| National median hourly earnings | £19.00 |
| National median weekly earnings | £673.10 |
| Highest published occupational median hourly earnings | £51.97 |
| Lowest published occupational median hourly earnings | £12.72 |
| Median occupational annual pay growth | 3.90% |
| Median occupational hourly pay growth | 4.60% |
| Median occupational weekly pay growth | 4.40% |
| Occupations recording hourly earnings growth, where available | 89.22% |
| Unadjusted national gender hourly earnings difference | 12.81% |
| National full-time and part-time hourly earnings difference | 28.30% |
| Selected business, data and technology occupations | 27 |
| Selected occupations above the national hourly benchmark | 85.19% |
| Analytical datasets exported | 7 |
| Interactive Power BI report pages | 5 |

## Power BI Dashboard

The analytical datasets generated through Python were used to develop a five-page interactive Power BI report, translating statistical findings into accessible business intelligence.

### Power BI Implementation

- Imported and transformed analytical datasets using Power Query.
- Established a one-to-one relationship between occupational earnings and subgroup earnings data using SOC 2020 occupational codes.
- Developed DAX measures for earnings, compensation benchmarks, pay growth and data coverage.
- Implemented interactive occupation slicers and configured visual interactions.
- Developed dynamic occupational summaries alongside fixed national benchmarks.
- Applied conditional formatting to highlight occupational earnings differences.
- Created ranked occupational comparisons, benchmark reference lines and scatter plots.
- Developed data coverage and analytical limitations reporting.
- Validated report values against the underlying Python analysis.

### Report Access

- [View the complete PDF report](dashboard/uk_occupational_earnings_dashboard_2026.pdf)
- [Download the interactive Power BI report (.pbix)](dashboard/uk_occupational_earnings_dashboard_2026.pbix)

The PBIX file requires Microsoft Power BI Desktop. The PDF provides a static version of the report for users without Power BI.

## Dashboard Previews

### Page 1 — Executive Overview

Provides a high-level summary of national earnings benchmarks, occupational pay growth, earnings distribution against national benchmarks and the highest-paying occupations by hourly earnings.

![Executive Overview](dashboard/01_executive_overview.png)

### Page 2 — Occupational Earnings

Examines occupational earnings distributions, the highest- and lowest-paying occupations by annual earnings, paid working hours and occupation-specific comparisons against national compensation benchmarks.

![Occupational Earnings](dashboard/02_occupational_earnings.png)

### Page 3 — Compensation & Pay Growth

Analyses annual, hourly and weekly earnings growth, identifies occupations experiencing the largest increases and decreases in annual earnings, and examines the relationship between annual earnings and pay growth.

![Compensation and Pay Growth](dashboard/03_compensation_pay_growth.png)

### Page 4 — Gender & Employment

Compares national and occupational hourly earnings across gender and employment types, highlighting unadjusted earnings differences and occupational compensation disparities.

![Gender and Employment](dashboard/04_gender_employment.png)

### Page 5 — Data Coverage & Quality

Evaluates the availability of occupational earnings estimates, subgroup data completeness, data preparation and validation procedures, and the analytical limitations associated with provisional survey data.

![Data Coverage and Quality](dashboard/05_data_coverage_quality.png)

## Data Quality and Coverage

| Measurement | Available Estimates | Missing Estimates | Coverage |
|---|---:|---:|---:|
| Annual earnings | 350 | 62 | 84.95% |
| Hourly earnings | 402 | 10 | 97.57% |
| Weekly earnings | 385 | 27 | 93.45% |
| Paid working hours | 372 | 40 | 90.29% |
| Gender hourly earnings comparison | 280 | 132 | 67.96% |
| Employment-type hourly earnings comparison | 256 | 156 | 62.14% |

Data quality procedures included:

- Standardisation of column names, data types and occupational identifiers.
- Validation of 412 unique four-digit SOC 2020 occupational groups.
- Verification of occupational identifier consistency across source datasets.
- Duplicate and missing-value assessments.
- Preservation of missing estimates without replacing them with zeros.
- Validation of dataset relationships and analytical outputs.
- Reconciliation of Power BI KPI values against Python analytical results.

## Business and Public Sector Applications

| Business Function | Potential Application |
|---|---|
| Human Resources | Compensation benchmarking and salary reviews |
| Finance | Workforce budgeting and labour cost forecasting |
| Recruitment | Competitive salary positioning and talent acquisition |
| Operations | Workforce planning and working hours analysis |
| Risk and Compliance | Evidence-based pay equity investigations |
| Business Strategy | Occupational compensation and labour market analysis |
| Government and Public Sector | Employment policy, skills development and economic research |

## Project Deliverables

- Fully documented Jupyter Notebook.
- Automated data cleaning and transformation functions.
- Integrated occupational earnings master dataset.
- Detailed occupational compensation benchmarks.
- Statistical analysis and visualisations.
- Seven reusable analytical CSV datasets.
- Five-page interactive Power BI report.
- Power BI data model and DAX measures.
- Complete PDF report.
- Five high-resolution dashboard previews.
- Business recommendations and analytical conclusions.

## Analytical Dataset Outputs

| Dataset | Description |
|---|---|
| `uk_occupational_earnings_master_2026.csv` | Integrated master dataset containing 551 occupational records |
| `detailed_occupational_earnings_2026.csv` | Detailed earnings and compensation data for 412 occupational groups |
| `gender_employment_earnings_2026.csv` | Occupational gender and employment-type hourly earnings comparisons |
| `business_data_technology_earnings_2026.csv` | Compensation analysis for selected business, data and technology occupations |
| `national_benchmark_summary_2026.csv` | Occupational earnings comparisons against national benchmarks |
| `annual_pay_growth_summary_2026.csv` | Summary of occupational earnings growth |
| `national_subgroup_benchmarks_2026.csv` | National hourly earnings benchmarks by gender and employment type |

## Reproducing the Analysis

### Python Analysis

1. Clone or download this repository.
2. Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

3. Obtain the corresponding 2026 provisional ASHE source datasets from the ONS.
4. Ensure the source file names and locations match the notebook configuration.
5. Open `uk_occupational_earnings_analysis_2026.ipynb` in Jupyter Notebook.
6. Run the notebook sequentially to reproduce the analysis and generate the analytical datasets.

### Power BI Report

1. Download the PBIX file from the `dashboard` directory.
2. Open the report using Microsoft Power BI Desktop.
3. Explore the five report pages and interactive occupation slicers.
4. To refresh the underlying data, update the Power Query source paths to the corresponding local CSV files.

## Analytical Limitations

- The analysis uses provisional survey estimates that may be subject to revision.
- Missing and suppressed estimates reduce coverage across certain occupational groups.
- Occupational summaries are unweighted across occupational groups.
- Occupational comparisons and correlations are descriptive rather than causal.
- Gender and employment-type earnings comparisons are unadjusted and include overtime.
- The calculated gender earnings difference should not be interpreted as the official ONS gender pay gap measure.
- Annual earnings changes are nominal rather than inflation-adjusted.
- Annual earnings estimates should not be interpreted as exclusively full-time salary benchmarks.
- Data availability does not guarantee statistical precision.
- Individual estimate precision has not been assessed using the corresponding coefficient of variation datasets.

## Future Development

- Statistical reliability and coefficient of variation analysis as a separate project.
- Regional occupational compensation benchmarking.
- Historical earnings and inflation-adjusted analysis.
- Longitudinal analysis of occupational earnings and compensation trends.

## Author

**Gabriel Johnson**

Data and Business Analyst | MSc Digital Business

[GitHub Portfolio](https://github.com/The-Analyst-Office)

## Acknowledgements

Office for National Statistics (ONS) — Annual Survey of Hours and Earnings.

This is an independent analytical portfolio project and is not commissioned or endorsed by the ONS.

## Data Licensing and Attribution

**Source:** Office for National Statistics (ONS), Annual Survey of Hours and Earnings (ASHE), 2026 provisional data.

Reuse of ONS data is subject to the applicable source licensing terms, including the Open Government Licence v3.0 where applicable.

[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)

[ONS Terms and Conditions](https://www.ons.gov.uk/help/termsandconditions)

All analytical interpretations, Python implementations and Power BI report designs presented in this project are independently developed for analytical and portfolio purposes.


Source: Office for National Statistics (ONS), Annual Survey of Hours and Earnings (ASHE), 2026 provisional data.
Data reused under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/), subject to applicable exclusions.
The analytical datasets presented in this repository have been adapted from the original ONS datasets. Data transformations, analytical interpretations and business recommendations are the author's own work.
