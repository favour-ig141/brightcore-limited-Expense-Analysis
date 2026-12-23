# Brightcore Solutions Ltd. — Expense Analysis Dashboard

## Project Overview

This project analyses operational expense information for Brightcore Solutions Ltd. using Power BI, Excel and DAX.

The objective is to examine company spending patterns, payment status, departmental cost distribution, vendor concentration and monthly expense trends.

The analysis is designed to provide management with clearer visibility into operational expenditure and support evidence-based financial and resource-allocation decisions.

## Business Problem

Businesses incur expenses across departments, vendors, cost centres and payment channels.

Without organised reporting, management may struggle to identify major spending areas, monitor outstanding obligations and understand changes in expenditure.

This project addresses the following business questions:

- What is the total recorded expense?
- How much has been paid and how much remains pending?
- Which departments account for the largest share of expenses?
- Which vendors account for the highest spending?
- How do expenses change over time?
- Which cost centres contribute most to expenditure?

## Dataset Description

The project documentation describes an expense transaction dataset with fields including:

- Transaction ID
- Department
- Vendor
- Payment Status
- Payment Method
- Cost Centre
- Expense Amount
- Expense Date

The underlying transaction dataset is not currently included in the public repository.

## Tools and Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX (Data Analysis Expressions)

## Data Preparation and Analysis

The documented preparation process included:

- Removing incomplete or inconsistent records.
- Converting expense values into numeric format.
- Standardising department and vendor names.
- Creating calculated measures for total expenses, paid expenses, pending expenses and monthly expense trends.
- Examining expense distribution across departments, vendors and cost centres.

## Key Performance Indicators

The existing dashboard documentation reports the following:

| KPI | Reported value |
|---|---:|
| Total expenses | Approximately ₦1.55 billion |
| Paid expenses | ₦578.80 million |
| Pending expenses | ₦966.95 million |
| Pending expense percentage | 62.56% |
| Monthly expense growth | 9% |

**Calculation note:** Paid and pending expenses sum to approximately ₦1,545.75 million. The ₦1.55 billion total is a rounded figure. The 62.56% pending share is calculated against the combined paid and pending amount.

## Key Findings

### 1. Departmental Spending

Operations and IT were reported to account for approximately 77% of total expenses.

This indicates that expenditure is concentrated in these departments and makes them important areas for further cost analysis.

### 2. Payment Status

Approximately 62.56% of recorded expenses were classified as pending.

This indicates a substantial outstanding payment balance in the dataset.

A pending status does not establish that a payment is overdue. Payment due dates would be needed to assess payment delays.

### 3. Vendor Spending Concentration

Local ISP, Google Cloud and generator fuel were identified among the major spending vendors or categories.

These expenses highlight the importance of monitoring recurring technology infrastructure and operational utility costs.

### 4. Monthly Expense Trend

The dashboard identifies May as the month with the highest recorded expense activity.

Further transaction-level analysis would be required to establish the reasons for the increase.

## Management Recommendations

Based on the reported findings, management could:

- Review spending within Operations and IT.
- Monitor outstanding expenses and reconcile payment records.
- Review recurring vendor expenditure for possible cost efficiencies.
- Investigate the May expense peak.
- Introduce periodic departmental and vendor spending reviews.
- Improve payment-status reporting by incorporating due dates and payment dates.

## Dashboard Preview

![Brightcore Expense Analysis Dashboard](brightcoresolutionsltd.png)

An additional dashboard image is available in the repository:

`brightocoresolutions.png`

## Limitations

- The underlying expense dataset is not currently included in the public repository.
- The Power BI report file is not currently included in the public repository.
- The results are reported from the existing dashboard documentation and have not been independently recalculated from source transactions.
- Pending payment status does not establish that an expense is overdue.
- The cause of the May expense peak has not been established.
- The reported figures should not be treated as independently audited company accounts.

## Project Outcome

This project demonstrates the application of Power BI, Excel and DAX to financial and operational expense reporting.

It highlights how business intelligence dashboards can support spending visibility, departmental cost analysis, vendor monitoring and management reporting.
