# Road Accident Analysis in India (2017–2022)

**Patterns, Causes, Severity & Risk Factors**

A Power BI analysis of 12,316 road accident records across India, built to identify high-risk time windows, leading causes, and severity patterns that could inform data-driven road safety interventions.

This was a data analytics project completed as part of the B.Tech Data Science curriculum at UPES, Dehradun.

---

## Overview

Road accidents remain a major public safety concern in India, but response strategies are often reactive rather than data-driven. This project analyzes six years of accident data to surface patterns in *when* accidents happen, *why* they happen, and *how severe* they tend to be — with the goal of pointing toward targeted, preventable interventions rather than generic advice.

## Objectives

- Analyze hourly and weekly accident patterns
- Identify the most frequent causes of road accidents
- Examine severity levels and vehicle involvement
- Understand the role of environmental and behavioral factors
- Translate findings into actionable road safety recommendations

## Dataset

- **12,316 accident records**, India, **2017–2022**
- Fields include accident date/time, day of week, vehicle type, cause, and severity classification

## Methodology

- Data cleaning and preprocessing in Power BI (handling missing values, categorizing variables)
- Exploratory visualization to detect temporal, categorical, and severity patterns
- Insight synthesis into a decision-support summary

## Key Findings

- **Peak risk window:** Accidents peak between **5 PM–7 PM** (evening rush), with early morning (1 AM–5 AM) the lowest-risk period.
- **Day of week:** Friday sees the sharpest spike (2,041 accidents), likely tied to end-of-week commuting and long-distance travel; weekends show a mild decline.
- **Leading causes:** Unsafe lane changes, careless driving, and priority violations together account for **over 45%** of all recorded accidents.
- **Vehicle involvement:** Automobiles and lorries are involved in the majority of accidents, consistent with their higher road presence and traffic density.
- **Severity:** 84.6% of accidents result in slight injury, 14.2% in serious injury, and 1.3% are fatal.

## Recommendations

- Enforce lane discipline and safe-driving rules, particularly around unsafe lane changes
- Increase traffic monitoring and enforcement during 5–7 PM peak hours
- Improve road lighting and signage in identified high-risk areas

## Files in This Repository

| File | Description |
|---|---|
| `poster.png` | One-page visual summary of the full analysis and findings |
| `road_accident_dashboard.pbix` | Power BI file with the full interactive dashboard (requires Power BI Desktop to open) |
| `road_accident_data.xlsx` | Cleaned dataset used for the analysis |
| `project_report.docx` | Full written report with methodology and detailed findings |

## Tools Used

Power BI (data cleaning, visualization, dashboarding), Excel

## Academic Context

Completed as a Data Science course project at the School of Computer Science, UPES, Dehradun, under the guidance of Suchetana Sadhukhan.
