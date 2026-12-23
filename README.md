# Building a Compensation & Benefits Health Tracker: An HR Analytics Dashboard

**Tools:** Excel (VLOOKUP, pivot tables, IF/IFS), Power BI | **Team project**, Mahindra University, HR Analytics

## Overview
A dashboard that tracks the cost and fairness of pay across departments and job levels, built from an HR dataset (financial year 2022-23). It surfaces where labour cost is concentrated, where bonuses are paid, and where pay sits below market.

## Objective
Build a Compensation & Benefits Health Tracker using four metrics: Compensation Expense Percent, Overtime Pay Percent, Performance Bonus Pay Percent and Labour Cost Factor, plus Compa-Ratio and industry benchmarking.

## Data
- About 500 regular-employee records: title, department, job function, salary, benefits, performance bonus, overtime hours, employee rating and satisfaction score.
- Standard working hours by role (separate sheet).
- Source: `[add dataset source / licence]`. Operating expense is taken from Infosys's March 2023 standalone financials. Salary benchmarks come from Indeed and Glassdoor.

## Method
1. **Cleaned the data:** removed irrelevant columns (names, DOB, supervisor, training fields), checked duplicates (none), standardized currency to INR, and removed employees with no working hours and non-regular records.
2. **Calculated fields:** regular compensation cost, total hours, full-time equivalent (FTE), hourly salary, overtime pay, tenure, and department salary midpoint.
3. **Created job levels** by splitting salary into quartiles.
4. **Benchmarked** salaries against industry figures with IF/IFS formulas.
5. **Built pivot tables and a dashboard** (Power BI front end).

## Metrics
| Metric | Definition |
|---|---|
| Compensation Expense % | Regular compensation cost / operating expense |
| Overtime Pay % | Overtime pay / operating expense |
| Performance Bonus Pay % | Performance bonus / operating expense |
| Labour Cost Factor | Regular compensation cost / FTE |
| Compa-Ratio | Monthly salary / department salary midpoint x 100 |

## Key findings
- **Production** carries 45.5% of overtime pay (Admin Offices lowest at 1.6%) and the highest Labour Cost Factor (about ₹12.5 crore vs about ₹0.3 crore for Admin Offices).
- **Performance bonuses are paid only in Sales** (7.37% performance bonus pay percent); Admin, IT/IS, Production and Software Engineering receive none.
- **Software Engineering and Admin salaries are below the industry benchmark.**
- **Highly rated employees (rating 5) received less bonus** than employees rated 1.

## Recommendations
- Introduce a performance bonus policy beyond Sales; many Production employees leave for better opportunities, so this is also a retention lever.
- Revisit the policy that gives employees rated 5 less bonus than lower-rated employees.
- Adjust Software Engineering and Admin pay toward industry benchmarks.
- Review overtime policy and delegation, especially in Production.

## Limitations
- Dataset covers FY 2022-23, while benchmarks are for 2023-24.
- Operating expense comes from a different company's financials and is used as a proxy, so the percentage metrics are best read as relative comparisons between departments.
- Several dataset issues (inconsistent title spellings, mixed data types, no sheet relationships) required manual cleaning.

## Files
- `HRA Project 2.xlsx`: data, process explanation, pivots, dashboard inputs, insights and recommendations.

## Authors
`Haritha Kirana Kumar & Prathiba Reddy`
