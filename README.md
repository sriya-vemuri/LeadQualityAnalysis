# Aarki Lead Quality Analysis

This project analyzes lead quality for Aarki to identify the strongest drivers of conversion, understand how lead quality changed over time, and recommend business actions to improve final closed lead performance.

## Overview

The analysis focuses on three main business questions:

1. How did lead quality change over time?
2. What factors most strongly influenced whether a lead became closed?
3. What actions could improve the blended closed rate without requiring new investment?

This project combines Python-based data cleaning, exploratory analysis, logistic regression, interaction modeling, and scenario analysis. Tableau was used to create visualizations and communicate findings.

## Business Objective

The main business objective was to determine whether Aarki could improve its blended closed lead rate from 8.1% to 9.6% by reallocating existing traffic, campaign mix, widget mix, and targeting strategy.

## Lead Quality Framework

Leads were grouped into three categories:

1. Good
2. Bad
3. Unknown

The most important final business outcome was whether a lead reached `Closed` status.

## Key Findings

### 1. Lead quality declined over time

A large share of leads remained unresolved throughout the period, with roughly 60% to 80% of leads per week falling into the unknown category.

Logistic regression showed that:

1. The probability of a lead reaching `Closed` status declined significantly over time
2. The probability of a lead being classified as bad increased over time

This suggests that the funnel became less efficient over time.

### 2. Strongest drivers of lead quality

The strongest drivers of lead quality were:

1. Marketing campaign
2. Traffic source
3. Debt level

Secondary drivers included:

1. Widget type
2. Geography / state

### 3. Campaign was the most important business lever

Best-performing campaigns included:

1. Debt Holding Tank
2. Financial Services
3. Credit

Lower-performing campaigns included:

1. Debt General
2. DebtReductionInc

One of the most important findings was that DebtReductionInc contributed very high lead volume but relatively poor conversion quality, making campaign reallocation a major opportunity.

### 4. Traffic source quality varied significantly

Traffic source played a major role in lead quality:

1. AdKnowledge delivered the strongest close quality
2. Call_Center also performed well
3. Google Search was one of the weakest-performing sources

This showed that lead quality depended not only on creative or messaging, but also on where traffic originated.

### 5. Debt level had a non-linear relationship with quality

Best-performing debt ranges included:

1. $70,001 to $90,000
2. $10,001 to $15,000
3. $90,001 to $100,000

Lower-performing ranges included:

1. $7,500 to $10,000
2. More than $100,000

This suggested that the right campaign needed to be matched with the right debt segment.

### 6. Simpler forms performed better

Single-page forms (`1DC`) generally outperformed two-page forms (`2DC`), suggesting that reduced form friction improved lead quality.

### 7. Combined optimization could exceed target

A combined business scenario using moderate changes across multiple levers projected a blended close rate of 10.3%, above the 9.6% target.

## Business Recommendations

Based on the analysis, the most actionable recommendations were:

1. Reallocate traffic away from weaker sources like Google Search toward stronger partners like AdKnowledge
2. Shift campaign volume away from weak performers like DebtReductionInc toward stronger campaigns
3. Align campaign messaging more closely with debt segments
4. Increase the share of stronger 1DC widget variants such as BlueMeter and Head2
5. Add qualification or soft-disqualification messaging for weak debt bands
6. Use geography as a secondary optimization variable instead of the primary one

## Scenario Analysis

Several business scenarios were tested to evaluate whether the target closed rate could be achieved.

### Scenario 1: Partner Reallocation

Shift Google Search traffic toward AdKnowledge to improve the blended close rate.

### Scenario 2: Campaign Rebalancing

Move lead volume away from weaker campaigns such as DebtReductionInc toward higher-performing campaigns such as Debt Holding Tank.

### Scenario 3: Debt Band Elimination

Reduce or soft-disqualify very low and very high debt bands that consistently underperform.

### Scenario 4: Widget Mix Optimization

Increase the share of high-performing widget/form combinations and reduce dependence on lower-performing high-volume creatives.

### Scenario 5: Combined Strategy

Apply moderate improvements across partner mix, campaign mix, widget mix, and debt filtering to exceed the target close rate.

## Results Snapshot

| Metric | Value |
|---|---:|
| Baseline close rate | 8.1% |
| Target close rate | 9.6% |
| Projected close rate after combined actions | 10.3% |
| Current CPL | $30 |
| Improved CPL after threshold | $33 |
| Annualized upside | $108,756 |

## Methods Used

### Data Cleaning

The raw Excel lead dataset was cleaned and standardized in Python.

Key steps included:

1. Parsing lead creation dates
2. Standardizing categorical variables
3. Handling missing or inconsistent values
4. Grouping lead outcomes into good, bad, and unknown
5. Creating modeling flags such as:
   1. `is_closed`
   2. `is_good_lead`
   3. `is_bad_lead`
   4. `is_unknown`

### Exploratory Analysis

Weekly trend analysis was used to study:

1. Good vs bad vs unknown lead mix
2. Closed rate over time
3. Good lead rate over time
4. Bad lead rate over time

### Statistical Modeling

Logistic regression was used to test significance and isolate independent drivers.

Models included:

1. Closed status vs time
2. Good lead status vs time
3. Bad lead status vs time
4. Business driver model using campaign, partner, debt level, and time
5. Creative driver model using widget type, partner, debt level, and time

### Interaction Modeling

A campaign × debt segment model was built to identify which campaign-audience combinations performed especially well or poorly.

### Scenario Simulation

What-if simulations were created to test whether the business could achieve the 9.6% target through reallocation alone.

## Tech Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | pandas, numpy |
| Statistical Modeling | statsmodels |
| Visualization | matplotlib, Tableau |
| Notebook Environment | Jupyter Notebook |
| Data Source | Excel |

## Repository Structure

```text
.
├── Code_Lead_Quality_Analysis.ipynb
├── Report_Lead_Quality_Analysis.pdf
├── README.md
└── data/
    └── Analyst_case_study_dataset_1_(1).xls
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib statsmodels xlrd openpyxl jupyter
```

### 3. Add the dataset

Place the Excel dataset inside the project folder or inside a `data/` directory.

Expected file name:

```text
Analyst_case_study_dataset_1_(1).xls
```

If your file path is different, update the notebook accordingly.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
Code_Lead_Quality_Analysis.ipynb
```

## Deliverables

This repository includes:

1. Python notebook for data cleaning and analysis
2. Final report summarizing the business findings
3. Statistical modeling results
4. Scenario analysis for decision-making
5. Tableau-based visualizations of lead quality drivers

## Dashboard / Supporting Files

You can include your dashboard or supporting materials here:

[Dashboard / Supporting Files](https://drive.google.com/drive/folders/19veGT9jlrdWLEsCcrLNCX48TJoyqpTZ-?usp=sharing)

## Why This Project Matters

This project shows how analytics can go beyond descriptive reporting and directly support business decisions. Instead of only identifying which segments perform well or poorly, the analysis connects statistical evidence with business scenario planning to recommend practical changes that improve lead quality and conversion outcomes.

## Author

Sai Sriya Vemuri

## License

This project is shared for educational and portfolio purposes.
