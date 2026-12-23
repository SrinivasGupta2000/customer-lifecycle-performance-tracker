# Customer Lifecycle Performance Tracker

A one-page monthly scorecard for a card portfolio that helps an analyst/manager investigate **why** customer numbers moved — not just whether they moved.

**Live preview:** https://srinivasgupta2000.github.io/customer-lifecycle-performance-tracker/

![Dashboard screenshot](docs/screenshot.png)

## The problem

Lifecycle, marketing and retention teams often stitch past performance together manually from multiple stakeholders. Worse, "churn" is usually reported as account closures only, which is clear but late: the customer has already gone. Silent leavers — accounts still open but inactive — are missed until much later, so retention teams act too late and cannot tell which customer segment is driving the change.

This tracker answers three questions on one screen: *Are we growing or shrinking? Is churn closures or silent inactivity? Which spend tier is driving it?*

## How it works (in five lines)

1. Sample data loads automatically, or you upload your own customer-month CSV (read in your browser only, never sent anywhere).
2. Each customer's consecutive zero-transaction months are counted; the third silent month (90 days) counts as inactive churn.
3. Monthly KPIs are aggregated by spend tier: active customers, acquisitions, churn split into closed vs. newly inactive, average spend, retention.
4. Pick a month and a spend tier to see KPI cards (vs. last month and vs. year ago), the acquisitions-vs-attrition trend, and the tier breakdown.
5. A reconciliation check (last month + acquisitions − closures = this month) and an auto-generated "so what" insight sit on the same screen.

## Key definitions

- **Churn** = account closed, **or** no customer-initiated transaction for 90 days. Interest and bank charges do not count as activity.
- **Closure churn vs. inactive churn** are shown separately: e.g. 20 closures out of 1,000 customers is 2% churn, but with 60 more silently inactive it is 8% — same data, very different decision.
- **Zero spend / zero balance** is tracked as an early warning, not as churn.
- **Spend tier** (Low / Medium / High) is fixed for sample customers and taken as supplied in an uploaded CSV. In production it should be derived upstream from prior-3-month average spend and held fixed, so churned customers do not automatically fall into "Low" and make the segmentation circular.
- Churn rates use customers at the **start of the month** as the denominator; retention = 1 − churn; average spend is per transacting customer.

## Tools used

- HTML, CSS and vanilla JavaScript in a single self-contained `index.html` (no framework, no chart library — the trend chart is hand-drawn SVG)
- Commented code in eight sections, written to be explainable line by line
- The same aggregation logic maps to SQL window functions + Power BI in a production setting

## Sample data

All data shown by default is **synthetic and made up for demonstration** — no real customers, no company data, no branding. It covers 18 months (Jul 2025–Dec 2026, 84,014 customer-month rows) generated with a seeded random generator, so it is identical on every load. Patterns are deliberately planted so there is a story to find: Low-tier churn rising over time, a festive-season spend spike, and acquisitions growing while the tier mix slips toward Low.

Example (Dec 2026): 5,660 active customers, 185 acquisitions, churn 1.47% = 0.62% closed + 0.85% newly inactive; Low-tier churn 2.37% vs. High-tier 0.59%.

Uploaded CSVs are processed locally in the browser and are not saved between visits.

## What I would build next

- SQL version of the KPI logic (customers + monthly_activity tables, streak logic with window functions) feeding a Power BI dashboard
- Spend tier computed from prior-3-month average spend in the data pipeline
- Retention strategy tracker: test-vs-control results for offers aimed at zero-spend customers before day 90
- Cohort view: churn by acquisition month, to check whether newer cohorts retain worse
