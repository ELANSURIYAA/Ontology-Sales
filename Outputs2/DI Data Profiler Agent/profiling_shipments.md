# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16 |
| Table Name | fourth_coffee.shipments |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| shipment_id | character varying | NO | 5 | 0 | 0.00 | SHIP001 | SHIP005 |  |
| supplier_id | character varying | NO | 4 | 0 | 0.00 | SUP001 | SUP004 |  |
| store_id | character varying | NO | 3 | 0 | 0.00 | STR001 | STR003 |  |
| dispatch_date | date | NO | 5 | 0 | 0.00 | 2026-11-25 | 2026-12-12 |  |
| arrival_date | date | YES | 3 | 2 | 40.00 | 2026-11-27 | 2026-12-05 |  |
| status | character varying | NO | 3 | 0 | 0.00 | DELIVERED | IN_TRANSIT |  |
| weight | numeric | NO | 5 | 0 | 0.00 | 42.00 | 120.50 | 81.50 |

# Value Distribution Summary

## status

| Value | Frequency |
| --- | ---: |
| DELIVERED | 3 |
| DISPATCHED | 1 |
| IN_TRANSIT | 1 |

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |
| arrival_date | 2026-11-27 | 2026-12-05 | 3 |
| dispatch_date | 2026-11-25 | 2026-12-12 | 5 |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| shipment_id | 7 | 7 | 7.00 |
| supplier_id | 6 | 6 | 6.00 |
| store_id | 6 | 6 | 6.00 |
| status | 10 | 10 | 10.00 |
