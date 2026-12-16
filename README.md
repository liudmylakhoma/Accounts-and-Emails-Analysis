# Accounts and Emails Analysis (E-Commerce Analytics)

An end-to-end SQL data preparation and visualization project in **Google BigQuery** and **Looker Studio** designed to analyze new account signups and email campaign performance (sent, opened, clicked) across countries and user segments.

---
Looker Studio Visualization link: https://datastudio.google.com/reporting/e53546e1-d49f-4415-b442-edf1a8eb44b9

## Project Overview

This project focuses on analyzing user account creation and email marketing activity in an e-commerce business.

The main goal was to combine data from several tables, prepare it for analysis using SQL, and create a dashboard to explore account registrations and email performance across different countries and user groups.

---
## Data Sources

The project uses seven tables from the `data-analytics-mate.DA` dataset in Google BigQuery.

| Table | Description |
|---|---|
| `account` | User account details and email preferences |
| `account_session` | Links user accounts with website sessions |
| `session` | Session information and dates |
| `session_params` | Additional session details, including country |
| `email_sent` | Records of sent email messages |
| `email_open` | Information about opened emails |
| `email_visit` | Information about visits generated through emails |

---
This query builds an analytical dataset that:

* **Aligns account and email timelines cleanly:** Calculates created accounts by session date (`s.date`) in `account_metrics` and email events (`sent_msg`, `open_msg`, `visit_msg`) by actual send date (`DATE_ADD(s.date, INTERVAL es.sent_date DAY)`) in `email_metrics`, then combines them via `UNION ALL` and aggregates in `combined_data` and `final_metrics`.
* **Supports multi-dimensional audience segmentation:** Preserves consistent dimensions (`date`, `country`, `send_interval`, `is_verified`, `is_unsubscribed`) to compare user behavior across email frequency settings, verification status, and subscription state.
* **Identifies top markets using window functions:** Uses `SUM() OVER (PARTITION BY country)` and `DENSE_RANK()` to calculate total accounts and sent emails per country across the entire period, filtering for markets in the **Top 10** by either metric.
* **Powers Looker Studio reporting:** Outputs a clean, ready-to-visualize table for country comparisons and time-series tracking of sent emails.

---
## Dashboard

The final dataset was connected to Looker Studio to create an interactive dashboard.

**[Open the Interactive Dashboard](https://datastudio.google.com/reporting/e53546e1-d49f-4415-b442-edf1a8eb44b9)**

The dashboard helps present the main results in a clear visual format and makes it easier to compare countries and monitor email activity over time.
---

## Tech Stack & Tools

- SQL
- Google BigQuery
- Looker Studio

## SQL Skills 

- Common Table Expressions (CTEs)
- INNER JOIN and LEFT JOIN
- UNION ALL
- COUNT(DISTINCT)
- GROUP BY and aggregate functions
- Window functions
- SUM() OVER()
- PARTITION BY
- DENSE_RANK()
- DATE_ADD()
- Date calculations
- Data transformation and preparation
- Data segmentation
- Country ranking
- Preparing datasets for visualization

---

## Query Logic

The query processes the data in sequential stages:

1. **`account_metrics`**: Aggregates distinct created accounts (`COUNT(DISTINCT a.id)`) by session date, country, `send_interval`, `is_verified`, and `is_unsubscribed`.
2. **`email_metrics`**: Aggregates distinct sent (`es.id_message`), opened (`eo.id_message`), and clicked/visited (`ev.id_message`) emails by actual send date and the same user/country dimensions.
3. **`combined_data`**: Stacks both datasets using `UNION ALL` with zero-padded placeholder columns for missing metrics in each stream.
4. **`final_metrics`**: Groups by all five dimensions and sums metrics so each unique combination has a single consolidated row.
5. **`country_data` & `rank_data`**: Computes country-level totals (`total_country_account_count`, `total_country_sent_count`) and assigns dense ranks (`rank_total_country_sent_count`, `rank_total_country_account_count`).
6. **Final output**: Filters rows where `rank_total_country_account_count <= 10 OR rank_total_country_sent_count <= 10`, ordered by `date` and `country`.

---
## Final Summary

This project demonstrates how SQL can be used to combine data from multiple sources and prepare it for business analysis.

By connecting account registration data with email campaign statistics, I created a unified dataset that allows user activity and email performance to be explored across different countries and segments.

The final output was used to build a Looker Studio dashboard, turning the SQL results into an easy-to-understand visual report.
