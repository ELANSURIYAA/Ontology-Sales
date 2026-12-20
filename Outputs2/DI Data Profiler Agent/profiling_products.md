# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16 |
| Table Name | fourth_coffee.products |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| product_id | character varying | NO | 8 | 0 | 0.00 | PROD001 | PROD008 |  |
| name | character varying | NO | 8 | 0 | 0.00 | Arabica Espresso Beans | Vanilla Latte |  |
| category | character varying | NO | 4 | 0 | 0.00 | BEVERAGE | TEA |  |
| price | numeric | NO | 8 | 0 | 0.00 | 3.25 | 21.00 | 9.25 |
| origin | character varying | YES | 2 | 2 | 25.00 | Colombia | Indonesia |  |
| is_organic | boolean | NO | 2 | 0 | 0.00 | False | True |  |
| supplier_id | character varying | NO | 4 | 0 | 0.00 | SUP001 | SUP004 |  |

# Value Distribution Summary

## category

| Value | Frequency |
| --- | ---: |
| BEVERAGE | 3 |
| COFFEE_BEANS | 2 |
| MERCHANDISE | 1 |
| PASTRY | 1 |
| TEA | 1 |

## origin

| Value | Frequency |
| --- | ---: |
| India | 4 |
| Colombia | 1 |
| Indonesia | 1 |
|  | 2 |

## is_organic

| Value | Frequency |
| --- | ---: |
| false | 5 |
| true | 3 |

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| product_id | 7 | 7 | 7.00 |
| name | 9 | 22 | 15.50 |
| category | 3 | 12 | 8.25 |
| origin | 5 | 9 | 6.67 |
| supplier_id | 6 | 6 | 6.00 |
