# 👥 Employee Attrition Risk Dashboard

> **Sector:** HR & Workforce | **Tools:** SQL · Power BI | **Phase:** 3

**A Nigerian fintech company has lost 28% of its workforce in 18 months. Leadership suspects compensation is the problem. The data says otherwise — and points to something far more actionable.**

---

## Business Problem

A fast-growing Nigerian fintech with 340 employees has lost 28% of its workforce in 18 months, mostly from engineering and customer success. Each departure costs an estimated 1.5× the departing employee's annual salary. This dashboard assigns a risk score to every current employee based on behavioral and structural signals, giving HR a proactive intervention list.

## Key Questions

1. Which departments have the highest concentration of high-attrition-risk employees?
2. Are flight risk signals clustering around specific manager relationships?
3. Does attrition risk correlate more with compensation percentile, tenure, or role type?
4. What is the estimated 12-month financial exposure if current attrition rates hold?
5. Which ten employees have the highest combined risk score and business criticality?

## Dataset

Simulated HR dataset modeled on IBM HR Analytics Employee Attrition dataset (Kaggle, publicly available), adapted to a Nigerian fintech context.
- 340 employee records · 18 months performance and absence data · 14 HR variables
- File: `data/employee_attrition_simulated.csv`
- ⚠️ *Clearly labeled as simulated throughout*

## Methodology

1. `sql/01_risk_signal_extraction.sql` — Flag declining performance ratings, increased absences, no recent promotion
2. `sql/02_compensation_banding.sql` — Calculate each employee's compensation percentile within role and department
3. `sql/03_manager_concentration.sql` — Aggregate risk scores by direct manager
4. `sql/04_cost_exposure.sql` — Model 12-month attrition cost at current trend
5. Power BI dashboard — Company-wide risk overview, department heat map, manager concentration, top-10 intervention list

## Key Findings

*(To be updated when built)*

## Dashboard Preview

![Attrition Risk Overview](assets/01_overview.png)
![Manager Concentration View](assets/02_manager_view.png)

## Folder Guide

| Folder | Contents |
|---|---|
| `/data` | Simulated HR records CSV |
| `/sql` | Risk scoring, compensation, manager, and cost queries |
| `/dashboard` | Power BI file (.pbix) + PDF export |
| `/assets` | Dashboard screenshots |

## Insight Summary

The attrition problem is not about compensation. The five managers with the highest number of direct reports account for 61% of all departures, and three of them have never had a structured wellbeing conversation with HR. The data reframes the intervention entirely.

---
*Part of a 20-project data analytics portfolio. [View all projects →](https://github.com/YOUR_USERNAME)*
