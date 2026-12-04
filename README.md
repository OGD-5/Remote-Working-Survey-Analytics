# Remote Work Intelligence, Employee Productivity & Workplace Experience Analysis (2020–2021)

**Author:** Olabode Goodness Daniel (OGD Analytics)  
**Programme:** AnalystLab Africa – Experience Lab Internship Programme (Week 7, Track A: Data Analytics)  
**Tools:** Python, Pandas, NumPy, Jupyter Notebook, Microsoft Power BI, Power Query, DAX

---

## 1. Project Overview

This project investigates remote-working patterns, employee productivity perceptions, workplace flexibility, organisational support and workplace policies using two cross-sectional survey datasets from 2020 and 2021.

The analysis combines 3,019 survey responses to examine how employee preferences and workplace experiences differed across the two survey samples.

The project delivers a five-page interactive Power BI dashboard supported by Python-based data preparation, data quality assessment, KPI documentation, validation evidence and an executive summary.

The goal is to provide HR leaders and workplace strategy teams with insights that can support more informed decisions about remote work, hybrid arrangements and employee experience.

## 2. Business Problem

Organisations navigating post-pandemic workplace strategies face an important challenge: balancing employee demand for flexibility with collaboration, productivity, organisational support and management effectiveness.

Without properly understanding employee experiences and preferences, organisations risk introducing workplace policies that do not reflect actual employee needs.

This project investigates the data behind these workplace decisions.

### Key Business Questions

1. How did reported remote-working participation and preferred remote time shift between the 2020 and 2021 survey samples?
2. How large was the gap between actual and preferred working arrangements across industries, geographies and organisation sizes?
3. How did employees and managers perceive hourly productivity when working remotely compared with working at the employer's workplace?
4. How did organisational support, collaboration and daily time allocation differ between remote and office days?
5. Which remote-working barriers were most significant in 2020, and which improved or worsened in 2021?
6. How did employers update workplace policies, hybrid attendance requirements and management practices in 2021?

## 3. Project Objectives

- Analyse remote-working participation and employee preferences across the two survey samples.
- Investigate gaps between actual and preferred remote-working arrangements.
- Examine perceived productivity and organisational support.
- Understand how employees allocated time on remote and office days.
- Identify major barriers affecting remote-working experiences.
- Evaluate changes in organisational workplace policies and management perceptions.
- Develop an interactive dashboard to communicate findings to decision-makers.

## 4. Dataset Description

The analysis uses two survey datasets:

| Dataset | Records | Original Columns |
|---|---:|---:|
| 2020 Remote Working Survey | 1,507 | 73 |
| 2021 Remote Working Survey | 1,512 | 109 |
| **Combined dataset** | **3,019** | Harmonised structure |

### Data Files

- `2020_rws.csv`: Raw 2020 survey dataset.
- `2021_rws.csv`: Raw 2021 survey dataset.
- `fact_rws_respondents.csv`: Cleaned and harmonised respondent-level dataset.
- `fact_barriers_2020_maxdiff.csv`: Aggregated 2020 Best-Worst Scaling barrier scores.
- `fact_barriers_2021_trends.csv`: Aggregated 2021 six-month barrier trajectory metrics.

### Important Data Consideration

The two datasets contain overlapping Response ID values. A composite primary key, `Survey_Record_Key`, was therefore created alongside a `Survey_Year` attribute to preserve record uniqueness.

## 5. Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data preparation, cleaning and validation |
| Pandas | Data manipulation and harmonisation |
| NumPy | Numerical operations |
| Jupyter Notebook | Analytical workflow and documentation |
| Power Query | Power BI data transformation |
| DAX | KPI development and analytical measures |
| Power BI Desktop | Interactive dashboard development |

## 6. Methodology and Data Engineering

The project followed a structured data preparation and analysis workflow.

### 6.1 Data Inspection and Quality Assessment

- Examined both survey datasets and their schemas.
- Checked Response ID uniqueness within each file.
- Identified complete ID overlap across the two datasets.
- Created a composite primary key to distinguish survey records.
- Reviewed missing values and conditional survey responses.

### 6.2 Data Cleaning and Harmonisation

- Standardised trailing "Services" suffixes across seven industries.
- Extracted and aligned eight broad occupation groups.
- Unified sole-trader organisation-size labels.
- Normalised percentage and productivity response scales.
- Created a harmonised respondent-level dataset.

### 6.3 Instrument Separation

The two survey instruments measured remote-working barriers differently.

- The 2020 survey used MaxDiff Best-Worst Scaling.
- The 2021 survey captured six-month worsening and improvement trajectories.

These measurements were kept in separate analytical tables to prevent invalid direct aggregation across years.

### 6.4 Power BI Data Modelling

The cleaned datasets were imported into Power BI for analysis and visualisation.

A total of 18 DAX measures were developed with explicit blank and empty-string handling to ensure that conditional survey questions used appropriate denominators.

This prevented respondents who skipped questions from distorting calculated percentages.

## 7. Dashboard Overview

The project includes a five-page interactive Power BI dashboard.

### Dashboard Page 1: Overview

**Focus:** Survey coverage, remote-working participation and workplace composition.

Key areas:
- Sample coverage.
- Remote-working participation rates.
- Flexibility gap distribution.
- Industry and occupation composition.

### Dashboard Page 2: Preferences

**Focus:** Actual versus preferred remote-working arrangements.

Key areas:
- Actual remote-working patterns.
- Preferred remote-working arrangements.
- Post-COVID steady-state preferences.
- Metro versus Regional comparisons.
- Organisation size and industry comparisons.

### Dashboard Page 3: Experience

**Focus:** Employee productivity and workplace experience.

Key areas:
- Self-reported hourly productivity.
- Organisational support trends.
- Daily time allocation.
- Employee wellbeing.
- Remote versus office-day experiences.

### Dashboard Page 4: Barriers

**Focus:** Challenges affecting remote-working experiences.

Key areas:
- 2020 MaxDiff barrier significance ranking.
- 2021 six-month worsening and improvement trajectories.
- Comparison of technical and social barriers.

### Dashboard Page 5: Policies & Hybrid

**Focus:** Employer workplace policies and management practices.

Key areas:
- 2021 workplace policy updates.
- Employee sentiment.
- Mandatory office attendance.
- Pay-cut trade-off willingness.
- Manager perceptions of remote teams.

## 8. Key Analytical Findings

### 1. Stable Demand for Hybrid Working

Post-COVID steady-state remote-working preferences remained almost identical across the two survey samples:

- 2020: 51.1%.
- 2021: 51.7%.

Meanwhile, actual remote-working participation declined from 66.7% in the 2020 peak-lockdown sample to 49.3% in 2021.

This indicates continued demand for flexible working arrangements despite changes in actual working patterns.

### 2. Growing Unmet Flexibility Demand

The proportion of employees wanting more remote work than their current arrangement increased from 25.1% in 2020 to 34.7% in 2021.

The gap was particularly notable among:

- Regional workers: 50.3% actual versus 56.6% preferred.
- Employees in mid-sized organisations with 5–199 employees.

### 3. Higher Perceived Productivity but Lower Organisational Support

Respondents reporting higher hourly productivity while working remotely increased:

- 2020: 53.5%, with a mean reported productivity difference of +13.0%.
- 2021: 63.9%, with a mean reported productivity difference of +17.4%.

However, perceived employer encouragement of remote work declined from 76.4% to 62.8%, a reduction of 13.6 percentage points.

This highlights a potential disconnect between employee productivity perceptions and organisational support.

### 4. Commute Savings Were Reallocated

Remote-working days saved an average of 1.10 hours per day in commuting and preparation time.

- 2020: 1.13 hours.
- 2021: 1.07 hours.

Workers reinvested some of this time into additional working hours and personal or family activities.

### 5. Isolation Emerged as the Main Worsening Barrier

While technical barriers such as software, IT equipment and health and safety improved substantially in 2021, feelings of exclusion and isolation recorded net deterioration.

- Worsened: 24.1%.
- Improved: 18.3%.
- Net deterioration: 5.8 percentage points.

This highlights the importance of maintaining employee connection and collaboration in remote-working environments.

### 6. Manager Confidence and Performance Management

Among managers overseeing remote staff in the 2021 sample:

- 73.6% reported strong team cohesion.
- 71.4% of all managers rated remote teams as more productive.
- Only 48.1% found it easy to manage poor performers remotely.

The findings suggest that positive perceptions of remote-team productivity do not necessarily translate into confidence in every aspect of remote performance management.

## 9. Business Recommendations

Based on the findings, organisations should consider the following:

1. **Develop evidence-based hybrid policies:** Align workplace arrangements with employee preferences while considering operational requirements.

2. **Address the flexibility gap:** Investigate why employees in particular regions and organisation sizes report wanting more remote-working opportunities.

3. **Strengthen organisational support:** Review workplace policies and management practices to ensure that employees have the support needed to work effectively.

4. **Prioritise employee connection:** Introduce intentional collaboration, communication and inclusion practices to address isolation.

5. **Improve remote performance management:** Establish clear performance expectations and measurable outcomes rather than relying solely on physical visibility.

6. **Evaluate workplace policies regularly:** Use employee feedback and performance indicators to assess whether hybrid arrangements are meeting organisational and employee needs.

## 10. Assumptions and Limitations

### Cross-Sectional Survey Design

The 2020 sample (n = 1,507) and 2021 sample (n = 1,512) are independent samples without respondent-level linking.

Year-over-year comparisons therefore represent sample-level differences rather than individual longitudinal changes.

### Different Reference Periods

Survey questions used different reference periods, including "Last 3 Months", "This Year" and "Last 6 Months".

Visuals should be interpreted using their explicitly labelled reference periods.

### Self-Reported Productivity

Productivity measures represent respondents' perceptions of hourly productivity rather than independently audited output measures.

### Observational Scope

The findings demonstrate reported patterns and associations, not causal relationships.

Metro and Regional comparisons should not be interpreted as nationally weighted population estimates.

## 11. Repository Structure

```text
Week 7-Olabode Goodness Daniel - Data Analytics/
│
├── 01_Data/
│   ├── 2020_rws.csv
│   ├── 2021_rws.csv
│   ├── fact_rws_respondents.csv
│   ├── fact_barriers_2020_maxdiff.csv
│   └── fact_barriers_2021_trends.csv
│
├── 02_Scripts/
│   └── week7_rws_data_prep.ipynb
│
├── 03_Dashboard/
│   ├── Remote_Work_Intelligence_Dashboard.pbix
│   └── screenshots/
│
├── 04_Documentation/
│   ├── 01_Data_Quality_Assessment.pdf
│   ├── 02_KPI_Definition_Sheet.pdf
│   ├── 03_Validation_Evidence.pdf
│   └── 04_Executive_Summary.pdf
│
└── README.md
```

## 12. Project Deliverables

- Python ETL and data harmonisation notebook.
- Cleaned and harmonised respondent-level dataset.
- Separate analytical tables for 2020 and 2021 barrier measurements.
- Five-page interactive Power BI dashboard.
- Data Quality Assessment report.
- KPI Definition Sheet.
- Validation Evidence document.
- Executive Summary with findings and recommendations.

## 13. Key Learning Outcomes

Through this project, I strengthened my ability to:

- Work with multiple survey datasets and harmonise inconsistent schemas.
- Identify and resolve duplicate identifiers across independent datasets.
- Handle conditional survey responses and denominator-sensitive calculations.
- Apply Python to data preparation and validation.
- Develop DAX measures for reliable analytical reporting.
- Translate employee survey responses into workplace intelligence.
- Communicate analytical findings through interactive business dashboards.

---

**Project:** Remote Work Intelligence, Employee Productivity & Workplace Experience Analysis (2020–2021)

**Author:** Olabode Goodness Daniel (OGD Analytics)

**Programme:** AnalystLab Africa Experience Lab Internship Programme, Week 7, Track A: Data Analytics
