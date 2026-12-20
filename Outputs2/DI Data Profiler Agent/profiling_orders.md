# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16 |
| Table Name | fourth_coffee.orders |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| order_id | character varying | NO | 8 | 0 | 0.00 | ORD001 | ORD008 |  |
| customer_id | character varying | NO | 5 | 0 | 0.00 | CUST001 | CUST005 |  |
| store_id | character varying | NO | 3 | 0 | 0.00 | STR001 | STR003 |  |
| timestamp | timestamp without time zone | NO | 8 | 0 | 0.00 | 2026-12-01 09:15:00 | 2026-12-06 17:25:00 |  |
| total | numeric | NO | 7 | 0 | 0.00 | 9.00 | 30.50 | 16.66 |
| status | character varying | NO | 3 | 0 | 0.00 | COMPLETED | PROCESSING |  |
| payment_method | character varying | NO | 5 | 0 | 0.00 | CARD | WALLET |  |

# Value Distribution Summary

## status

| Value | Frequency |
| --- | ---: |
| COMPLETED | 6 |
| PLACED | 1 |
| PROCESSING | 1 |

## payment_method

| Value | Frequency |
| --- | ---: |
| CARD | 3 |
| UPI | 2 |
| CASH | 1 |
| GIFT_CARD | 1 |
| WALLET | 1 |

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |
| timestamp | 2026-12-01 | 2026-12-06 | 6 |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| order_id | 6 | 6 | 6.00 |
| customer_id | 7 | 7 | 7.00 |
| store_id | 6 | 6 | 6.00 |
| status | 6 | 10 | 8.00 |
| payment_method | 4 | 9 | 5.38 |
