# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16 |
| Table Name | fourth_coffee.customers |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| customer_id | character varying | NO | 5 | 0 | 0.00 | CUST001 | CUST005 |  |
| name | character varying | NO | 5 | 0 | 0.00 | Aarav Sharma | Sofia Garcia |  |
| email | character varying | NO | 5 | 0 | 0.00 | aarav.sharma@example.com | sofia.garcia@example.com |  |
| loyalty_tier | character varying | NO | 4 | 0 | 0.00 | BRONZE | SILVER |  |
| join_date | date | NO | 5 | 0 | 0.00 | 2023-08-05 | 2025-06-18 |  |
| total_spend | numeric | NO | 5 | 0 | 0.00 | 48.00 | 510.25 | 206.58 |

# Value Distribution Summary

## loyalty_tier

| Value | Frequency |
| --- | ---: |
| SILVER | 2 |
| BRONZE | 1 |
| GOLD | 1 |
| PLATINUM | 1 |

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |
| join_date | 2023-08-05 | 2025-06-18 | 5 |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| customer_id | 7 | 7 | 7.00 |
| name | 9 | 13 | 11.20 |
| email | 22 | 26 | 24.20 |
| loyalty_tier | 4 | 8 | 6.20 |
