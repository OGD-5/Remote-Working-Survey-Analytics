# Remote Work Intelligence, Employee Productivity & Workplace Experience Analysis (2020–2021)

**Author:** Olabode Goodness Daniel (OGD Analytics)  
**Programme:** AnalystLab Africa — Experience Lab Internship Programme (Week 7, Track A: Data Analytics)  
**Tech Stack:** Python (Pandas, NumPy), Jupyter Notebook, Microsoft Power BI Desktop (Power Query, DAX)

---

## 1. Project Overview & Business Problem
Organizations navigating post-pandemic workplace strategy must balance employee demand for flexibility against operational collaboration, management oversight, and equitable policy design. This project analyzes two cross-sectional remote-working survey datasets (`2020_rws.csv` and `2021_rws.csv`, combined $N = 3,019$) to deliver an interactive **5-page Power BI Remote Work Intelligence Dashboard** and supporting analytical documentation for HR leaders and workplace strategy teams.

### Key Business Questions Investigated
1. How did reported remote-working participation and preferred remote time shift between the 2020 and 2021 survey samples?
2. How wide is the flexibility gap between actual and preferred working arrangements across industries, geographies (Metro vs. Regional), and organization sizes?
3. How do employees and managers perceive hourly productivity when working remotely versus at the employer's workplace?
4. How did perceived organizational support, collaboration, and daily time allocation (commuting, working, personal/family, caring) differ between remote and office days?
5. Which barriers to remote work were most significant in 2020, and which worsened or improved over 2021?
6. How have employers updated workplace policies, hybrid attendance mandates, and management practices in 2021?

---

## 2. Repository & Submission Structure
```text
Week 7-Olabode Goodness Daniel - Data Analytics/
├── 01_Data/
│   ├── 2020_rws.csv                       # Raw 2020 survey dataset (1,507 rows x 73 cols)
│   ├── 2021_rws.csv                       # Raw 2021 survey dataset (1,512 rows x 109 cols)
│   ├── fact_rws_respondents.csv           # Cleaned, harmonized combined table (3,019 rows)
│   ├── fact_barriers_2020_maxdiff.csv     # Aggregated 2020 Best-Worst Scaling barrier scores
│   └── fact_barriers_2021_trends.csv      # Aggregated 2021 6-month barrier trajectory metrics
├── 02_Scripts/
│   └── week7_rws_data_prep.ipynb          # Python ETL, harmonization & validation notebook
├── 03_Dashboard/
│   ├── Remote_Work_Intelligence_Dashboard.pbix  # 5-page interactive Power BI report
│   └── screenshots/                       # High-resolution exports of all 5 dashboard pages
├── 04_Documentation/
│   ├── 01_Data_Quality_Assessment.pdf     # Schema audit, missingness & harmonization log
│   ├── 02_KPI_Definition_Sheet.pdf        # DAX formulas, reference periods & denominators
│   ├── 03_Validation_Evidence.pdf         # Python vs. Power BI reconciliation proofs
│   └── 04_Executive_Summary.pdf           # Key findings & actionable HR recommendations
└── README.md


Methodology & Data EngineeringSchema & Key Integrity Audit: Confirmed zero duplicate Response ID values within each file, but identified a 100% ID overlap (1–1507) across files. Created a composite primary key (Survey_Record_Key) and Survey_Year attribute.

Category Harmonization: Standardized trailing " Services" suffixes across 7 industries, extracted and aligned all 8 broad occupation groups, unified sole-trader organization size labels, and normalized percentage/productivity response scales.

Instrument Separation: Kept 2020 MaxDiff Best-Worst Scaling barriers and 2021 6-month trajectory barriers in isolated analytical tables to prevent invalid cross-year aggregation.

Denominator-Safe DAX Modeling: Built 18 DAX measures with explicit NOT ISBLANK and empty-string guards so conditional skip questions (e.g., manager items $n = 595$, workplace mandates $n = 762$, pay-cut willingness $n = 485$) never distort percentages.
5-Page Interactive Power BI Dashboard:
Page 1 — Overview: Sample coverage, participation rates, flexibility gap distribution, and industry/occupation mix.
Page 2 — Preferences: Actual vs. preferred vs. post-COVID steady-state demand across Metro/Regional, organization size, and top industries.
Page 3 — Experience: Self-reported hourly productivity, organizational support trends, daily time reallocation, and employee wellbeing.
Page 4 — Barriers: 2020 MaxDiff net significance ranking alongside 2021 6-month worsening vs. improving trajectories.
Page 5 — Policies & Hybrid: 2021 policy updates, sentiment, mandatory office shares, pay-cut trade-off willingness, and manager perceptions.

4. Key Analytical FindingsSteady-State Hybrid Equilibrium (~51–52%): While actual remote work settled from 66.7% (2020 peak lockdown) to 49.3% (2021), post-COVID steady-state preference remained virtually identical across both independent samples (51.1% in 2020; 51.7% in 2021), indicating strong long-term demand for 2.5–3 remote days per week.

Growing Unmet Flexibility Demand: The share of employees wanting more remote work than their current arrangement rose from 25.1% in 2020 to 34.7% in 2021, driven heavily by Regional workers (50.3% actual vs. 56.6% preferred) and mid-sized firms (5–199 employees).

Rising Self-Reported Productivity vs. Falling Organizational Support: Respondents reporting higher hourly productivity remotely increased from 53.5% (+13.0% mean) in 2020 to 63.9% (+17.4% mean) in 2021—even as perceived employer encouragement dropped by 13.6 pp (76.4% to 62.8%).

Commute Savings Reallocated to Both Work and Family: Remote days saved an average of 1.10 hours/day in commuting/preparation (1.13h in 2020; 1.07h in 2021), with workers reinvesting roughly ~0.3h into additional work hours and ~0.5–0.7h into personal and family time.

Isolation Emerged as the Primary Worsening Risk: While technical barriers (software, IT equipment, health & safety) improved substantially in 2021, feeling left out and/or isolated was the only barrier with a net deterioration (24.1% worsened vs. 18.3% improved, -5.8 pp).

Manager Confidence vs. Performance-Management Gap: Among 2021 managers overseeing remote staff ($n = 595$), 73.6% reported strong team cohesion and 71.4% of all managers ($n = 697$) rated remote teams more productive, yet only 48.1% found it easy to manage poor performers remotely.

5.Assumptions & Survey Limitations
Cross-Sectional Design: The 2020 ($n = 1,507$) and 2021 ($n = 1,512$) datasets are independent samples without respondent-level linking; year-over-year comparisons reflect sample-level shifts rather than individual longitudinal changes.

Reference-Period Differences: Survey windows vary across instruments (e.g., 2020 "Last 3 Months" vs. 2021 "This Year" and "Last 6 Months"); all visuals explicitly label their reference window.

Perceived vs. Objective Output: Productivity metrics represent self-reported hourly perceptions rather than independently audited output KPIs.

Observational Scope: Findings demonstrate statistical associations rather than causal proof, and Metro/Regional splits should not be treated as nationally weighted population estimates.