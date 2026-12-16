# Accounts and Emails Analysis (E-Commerce Analytics)

An end-to-end SQL data preparation and visualization project in **Google BigQuery** and **Looker Studio** designed to analyze new account signups and email campaign performance (sent, opened, clicked) across countries and user segments.

Looker Studio Visualization link: https://datastudio.google.com/reporting/e53546e1-d49f-4415-b442-edf1a8eb44b9
---

## Project Overview

In e-commerce analytics, combining user acquisition/account creation metrics with downstream email engagement metrics often leads to date mismatches or double counting. This query builds a unified analytical dataset that:

* **Aligns account and email timelines cleanly:** Calculates created accounts by session date (`s.date`) in `account_metrics` and email events (`sent_msg`, `open_msg`, `visit_msg`) by actual send date (`DATE_ADD(s.date, INTERVAL es.sent_date DAY)`) in `email_metrics`, then combines them via `UNION ALL` and aggregates in `combined_data` and `final_metrics`.
* **Supports multi-dimensional audience segmentation:** Preserves consistent dimensions (`date`, `country`, `send_interval`, `is_verified`, `is_unsubscribed`) to compare user behavior across email frequency settings, verification status, and subscription state.
* **Identifies top markets using window functions:** Uses `SUM() OVER (PARTITION BY country)` and `DENSE_RANK()` to calculate total accounts and sent emails per country across the entire period, filtering for markets in the **Top 10** by either metric.
* **Powers Looker Studio reporting:** Outputs a clean, ready-to-visualize table for country comparisons and time-series tracking of sent emails.

---

## Tech Stack & Tools

* **SQL / Data Warehouse:** Google BigQuery (`WITH` / CTEs, `UNION ALL`, window functions `SUM() OVER (...)`, `DENSE_RANK()`, date arithmetic with `DATE_ADD`, aggregations)
* **Data Visualization:** Looker Studio

---

## Data Sources & Query Logic

The query reads from the `data-analytics-mate.DA` dataset (`account`, `account_session`, `session`, `session_params`, `email_sent`, `email_open`, `email_visit`) and processes the data in sequential stages:

1. **`account_metrics`**: Aggregates distinct created accounts (`COUNT(DISTINCT a.id)`) by session date, country, `send_interval`, `is_verified`, and `is_unsubscribed`.
2. **`email_metrics`**: Aggregates distinct sent (`es.id_message`), opened (`eo.id_message`), and clicked/visited (`ev.id_message`) emails by actual send date and the same user/country dimensions.
3. **`combined_data`**: Stacks both datasets using `UNION ALL` with zero-padded placeholder columns for missing metrics in each stream.
4. **`final_metrics`**: Groups by all five dimensions and sums metrics so each unique combination has a single consolidated row.
5. **`country_data` & `rank_data`**: Computes country-level totals (`total_country_account_count`, `total_country_sent_count`) and assigns dense ranks (`rank_total_country_sent_count`, `rank_total_country_account_count`).
6. **Final output**: Filters rows where `rank_total_country_account_count <= 10 OR rank_total_country_sent_count <= 10`, ordered by `date` and `country`.

---

## Key Takeaways & Visualization

* **Top-market focus:** Filtering by Top 10 rank on either total accounts or total sent emails highlights primary markets such as the **United States** and **India**, alongside other ranked regions (including Canada, the United Kingdom, Germany, France, Spain, Italy, Taiwan, and Singapore).
* **Trend monitoring:** The time-series view tracks daily/periodic email volume (`sent_msg`) across segments and dates, making peaks and shifts easy to spot.
