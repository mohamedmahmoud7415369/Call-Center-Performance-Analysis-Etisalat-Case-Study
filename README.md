# Call Center Performance Analysis — Etisalat Case Study

## Project Link
- https://callcenter-insight-story.lovable.app/

## Overview
This project delivers a professional call center performance analytics solution for a telecommunications case study. It converts raw operational data into a structured Excel analytics model, then presents performance metrics through an interactive dashboard powered by Power Query, Power Pivot, and DAX.

## Business Objective
- Build an interactive performance dashboard for call center operations.
- Provide month-over-month productivity and efficiency insights.
- Validate invoice billable seconds and reconcile invoice variances.
- Support commission assessment with consistent agent-level analytics.

## Data Scope
The solution is built from multiple data domains:
- Productivity model: call activity, active lists, and date dimension.
- Invoice validation: two independent invoice sources for billable seconds.
- Commission assessment: sales, answered calls, quality, complaints, targets, and active roster data.

## Methodology
1. Data acquisition and quality assessment.
   - Collected raw CSV datasets and audited field quality.
2. Data preparation with Power Query.
   - Cleaned and standardized records, removed duplicates, and merged data into a trusted staging layer.
3. Star schema design.
   - Built a fact table for call performance and supporting dimension tables for dates, teams, and agent attributes.
4. Power Pivot modeling.
   - Established table relationships and created a clean analytical data model.
5. DAX measures.
   - Developed core KPI measures for call volume, AHT, break percentage, utilization, and productivity.
6. Excel dashboard design.
   - Created an interactive dashboard with slicers, month-over-month deltas, leaderboards, and operational summaries.

## Technical Workflow
- Power Query: Ingested and transformed raw CSV data into Excel-ready tables.
- Star Schema: Implemented a fact table plus related dimension tables for analytical consistency.
- Power Pivot: Configured model relationships to support accurate cross-filtering and aggregation.
- DAX: Authored measures for key performance indicators and comparative metrics.
- Excel Dashboard: Delivered an interactive presentation layer with user-driven filtering and trend analysis.

## Core KPI Framework
The analytics model includes the following KPIs:
- Total Answered Calls
- Average Handle Time (AHT)
- Break %
- Calls per Hour
- Total Staffed Time
- Outgoing Calls
- Average Talk Time
- Utilization %

## Dashboard Highlights
- Monthly KPI cards showing current values and percentage variance versus the prior month.
- Answered calls trend analysis across the reporting window.
- Share of calls by line of business.
- AHT analysis by team leader to identify coaching opportunities.
- Operational summary metrics for productivity and workforce utilization.
- Leaderboard table with interactive sorting of team leaders by performance.

## Insights from the Case Study
- Total Answered Calls decreased by 4.4% compared to the previous month.
- AHT increased by 7.9%, signaling reduced handling efficiency.
- Break % improved by 3.7%, indicating better break control.
- Mobile services account for the largest volume share.
- Performance variance across team leaders highlights potential coaching targets.
- High-AHT performers were identified for targeted improvement.

## Invoice Validation Summary
- Invoice 1 billable seconds: 33,306,599
- Invoice 2 billable seconds: 33,915,756
- Variance: +609,157 billable seconds
- The gap indicates differences in invoice logic and requires detailed reconciliation.

## Commission Assessment
- Integrated sales, call handling, quality, complaints, and target data.
- Created a consistent analytical foundation for agent and leader-level commission review.
- Prepared reporting outputs suitable for supervisor validation.

## Recommendations
- Use the dashboard as a monthly performance review tool.
- Target high-volume teams with AHT coaching interventions.
- Investigate low productivity per staffed hour.
- Maintain ongoing monitoring of break efficiency.
- Reconcile invoice variance drivers at the transaction level.
- Use agent-level insights to support fair commission and coaching decisions.

## Notes
- This README reflects the content and structure of the project described at the provided link.
- The solution is designed to support operational decision-making with clean data modeling and interactive Excel analytics.
