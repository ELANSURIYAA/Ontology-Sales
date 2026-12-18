# Table Information

| Field | Value |
| --- | --- |
| Database Name | PostgreSQL 16.15 |
| Table Name | quotetobooking.dim_product |

# Column Summary

| Column Name | Data Type | Nullable | Distinct Count | Null Count | Null % | Min | Max | Average |
| --- | --- | --- | ---: | ---: | ---: | --- | --- | --- |
| product_key | integer | NO | 10 | 0 | 0.00 | 1 | 10 | 5.50 |
| product_id | character varying | NO | 10 | 0 | 0.00 | C9300-48P | WBX-SUITE | |
| product_name | character varying | YES | 10 | 0 | 0.00 | Catalyst 9300 Switch | Webex Suite | |
| product_family | character varying | YES | 7 | 0 | 0.00 | Catalyst | Webex | |
| technology_domain | character varying | YES | 7 | 0 | 0.00 | Collaboration | Security - Zero Trust | |
| offer_type | character varying | YES | 3 | 0 | 0.00 | Hardware | Software Subscription | |
| business_entity | character varying | YES | 5 | 0 | 0.00 | Collaboration | Security | |

# Value Distribution Summary

## offer_type

| Value | Frequency |
| --- | ---: |
| Hardware | 5 |
| SaaS Subscription | 4 |
| Software Subscription | 1 |

## business_entity

| Value | Frequency |
| --- | ---: |
| Security | 4 |
| Meraki | 2 |
| Networking | 2 |
| Collaboration | 1 |
| Data Center | 1 |

# Date Statistics

| Column Name | Min Date | Max Date | Distinct Count |
| --- | --- | --- | ---: |

# Text Statistics

| Column Name | Min Length | Max Length | Average Length |
| --- | ---: | ---: | ---: |
| business_entity | 6 | 13 | 8.80 |
| offer_type | 8 | 21 | 12.90 |
| product_family | 3 | 9 | 6.70 |
| product_id | 8 | 11 | 9.40 |
| product_name | 10 | 32 | 20.50 |
| technology_domain | 13 | 26 | 20.40 |
