# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16.15 |
| Table Name | quotetobooking.dim_partner |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| partner_key | integer | NO | 6 | 0 | 0.00 | 1 | 6 | 3.50 |
| partner_id | character varying | NO | 6 | 0 | 0.00 | PTR-01 | PTR-06 | |
| partner_name | character varying | YES | 6 | 0 | 0.00 | CDW | World Wide Technology | |
| partner_type | character varying | YES | 4 | 0 | 0.00 | Direct | Value-Added Reseller | |
| partner_tier | character varying | YES | 5 | 0 | 0.00 | Authorized Distributor | Select | |
| route_to_market | character varying | YES | 3 | 0 | 0.00 | Direct | Two-Tier | |

# Value Distribution Summary

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| partner_id | 6 | 6 | 6.00 |
| partner_name | 3 | 21 | 9.67 |
| partner_tier | 3 | 22 | 11.33 |
| partner_type | 6 | 20 | 15.83 |
| route_to_market | 6 | 8 | 7.67 |
