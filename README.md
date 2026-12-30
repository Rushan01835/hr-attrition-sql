# HR Employee Attrition Analysis (SQL)

## Objective
Find which employee groups leave the company more often, and suggest what HR can do about it.

## Dataset
IBM HR Analytics Employee Attrition dataset (1,470 employees).

## Tools
MySQL Workbench

## SQL Concepts Used
Aggregations, CASE, subqueries, correlated subquery, CTEs, views, window functions (RANK, NTILE, LAG, running total).

## Key Findings
- Overall attrition is **16.12%** (237 of 1,470 employees).
- Overtime employees leave about 3x more: **30.53% vs 10.44%**.
- Employees without stock options have **24.41%** attrition.
- Frequent travellers have **24.91%** attrition vs **8.00%** for non-travellers.
- Entry-level (job level 1) attrition is **26.34%**.
- Sales has the highest department attrition (**20.63%**), R&D the lowest (**13.84%**).
- Overtime + low satisfaction + below-average income: **39.39%** attrition.

## Recommendations
1. Review workloads and limit overtime.
2. Consider stock options for employees who have none.
3. Rotate travel duties or add travel allowances.

*These findings show links in the data, not proven causes.*

## How to Run
1. Create the database and import `HR_Analytics.csv` as a table named `hr_analytics`.
2. Run the queries in `HR_Analytics_Project.sql` section by section.
