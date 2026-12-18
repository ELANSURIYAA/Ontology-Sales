# Business Glossary Data Dictionary

Business domain context file was not available in the repository at `Inputs/Sales.txt`. The glossary below is inferred from the provided sales schema metadata, relationships, and profiling results for the quote-to-booking sales subject area.

# Table: dim_contract

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_contract |
| Business Term | Contract Dimension |
| Business Definition | Reference table that stores contract attributes used to classify bookings by contract structure, duration, renewal behavior, and service coverage level. |
| Business Category | Contracts |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| contract_key | Contract Key | Surrogate key that uniquely identifies a contract record in the contract dimension. | integer | Contracts |
| contract_type | Contract Type | Describes the type of customer contract or entitlement associated with the booking, such as subscription, support, or enterprise agreement. | character varying | Contracts |
| term_months | Contract Term Months | Number of months covered by the contract term. | integer | Contracts |
| auto_renew_flag | Auto Renew Flag | Indicates whether the contract is set to renew automatically at the end of its term. | character | Contracts |
| coverage_level | Coverage Level | Describes the support or service coverage level provided under the contract. | character varying | Contracts |

---

# Table: dim_customer

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_customer |
| Business Term | Customer Dimension |
| Business Definition | Reference table that stores customer master attributes used to analyze bookings by customer identity, market segment, industry, account tier, and headquarters location. |
| Business Category | Customers |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| customer_key | Customer Key | Surrogate key that uniquely identifies a customer record in the customer dimension. | integer | Customers |
| customer_id | Customer ID | Business identifier assigned to the customer account. | character varying | Customers |
| customer_name | Customer Name | Official name of the customer organization. | character varying | Customers |
| segment | Customer Segment | Market segment to which the customer belongs, such as Enterprise, Service Provider, or Public Sector. | character varying | Customers |
| industry | Industry | Industry classification of the customer organization. | character varying | Customers |
| account_tier | Account Tier | Strategic importance or coverage tier assigned to the customer account. | character varying | Customers |
| hq_country | Headquarters Country | Country where the customer organization is headquartered. | character varying | Customers |
| hq_region | Headquarters Region | Broad geographic region where the customer headquarters is located. | character varying | Customers |

---

# Table: dim_date

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_date |
| Business Term | Date Dimension |
| Business Definition | Reference calendar table used to analyze bookings across standard calendar and fiscal reporting periods. |
| Business Category | Time |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| date_key | Date Key | Numeric surrogate or encoded key representing a reporting date. | integer | Time |
| full_date | Full Date | Actual calendar date represented by the date record. | date | Time |
| month_name | Month Name | Name of the calendar month for the date. | character varying | Time |
| calendar_year | Calendar Year | Four-digit calendar year for the date. | integer | Time |
| fiscal_year | Fiscal Year | Fiscal year label used for business reporting. | character varying | Time |
| fiscal_quarter | Fiscal Quarter | Fiscal quarter label used for business reporting. | character varying | Time |
| fiscal_period_seq | Fiscal Period Sequence | Sequential number representing the fiscal period ordering within the reporting calendar. | integer | Time |

---

# Table: dim_geography

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_geography |
| Business Term | Geography Dimension |
| Business Definition | Reference table that stores geographic attributes used to analyze bookings by sales region, theater, and country. |
| Business Category | Geography |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| geography_key | Geography Key | Surrogate key that uniquely identifies a geography record in the geography dimension. | integer | Geography |
| region | Region | High-level geographic region used for sales reporting, such as Americas, EMEA, or APJC. | character varying | Geography |
| theater | Theater | Sales theater or subregional operating area within a region. | character varying | Geography |
| country | Country | Country associated with the geography record. | character varying | Geography |

---

# Table: dim_partner

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_partner |
| Business Term | Partner Dimension |
| Business Definition | Reference table that stores channel partner attributes used to analyze bookings by partner identity, type, tier, and route to market. |
| Business Category | Partners |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| partner_key | Partner Key | Surrogate key that uniquely identifies a partner record in the partner dimension. | integer | Partners |
| partner_id | Partner ID | Business identifier assigned to the partner organization. | character varying | Partners |
| partner_name | Partner Name | Official name of the partner organization involved in the sale. | character varying | Partners |
| partner_type | Partner Type | Classification of the partner based on engagement model, such as distributor, reseller, or direct. | character varying | Partners |
| partner_tier | Partner Tier | Program tier or accreditation level assigned to the partner. | character varying | Partners |
| route_to_market | Route to Market | Sales channel path through which the product or service is sold. | character varying | Partners |

---

# Table: dim_product

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_product |
| Business Term | Product Dimension |
| Business Definition | Reference table that stores product and offer attributes used to analyze bookings by product identity, family, technology domain, offer type, and business entity. |
| Business Category | Products |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| product_key | Product Key | Surrogate key that uniquely identifies a product record in the product dimension. | integer | Products |
| product_id | Product ID | Business identifier or SKU assigned to the product or offer. | character varying | Products |
| product_name | Product Name | Descriptive name of the product or offer sold. | character varying | Products |
| product_family | Product Family | Higher-level grouping of related products within the portfolio. | character varying | Products |
| technology_domain | Technology Domain | Technology area or solution domain to which the product belongs. | character varying | Products |
| offer_type | Offer Type | Commercial offering model for the product, such as hardware, SaaS subscription, or software subscription. | character varying | Products |
| business_entity | Business Entity | Internal business unit or organizational entity responsible for the product. | character varying | Products |

---

# Table: dim_sales_rep

## Table Information

| Field | Value |
|--------|-------|
| Table Name | dim_sales_rep |
| Business Term | Sales Representative Dimension |
| Business Definition | Reference table that stores sales representative attributes used to analyze bookings by seller identity, role, team, and coverage segment. |
| Business Category | Sales Organization |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| sales_rep_key | Sales Representative Key | Surrogate key that uniquely identifies a sales representative record in the sales representative dimension. | integer | Sales Organization |
| rep_id | Sales Representative ID | Business identifier assigned to the sales representative. | character varying | Sales Organization |
| rep_name | Sales Representative Name | Full name of the sales representative associated with the booking. | character varying | Sales Organization |
| sales_role | Sales Role | Job role or selling function performed by the sales representative. | character varying | Sales Organization |
| sales_team | Sales Team | Team or territory group to which the sales representative belongs. | character varying | Sales Organization |
| segment_covered | Covered Segment | Customer segment for which the sales representative has coverage responsibility. | character varying | Sales Organization |

---

# Table: fact_bookings

## Table Information

| Field | Value |
|--------|-------|
| Table Name | fact_bookings |
| Business Term | Bookings Fact |
| Business Definition | Transactional fact table that records booked sales order lines and associated measures for revenue, contract value, pricing, discounts, and dimensional context. |
| Business Category | Sales Transactions |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| booking_id | Booking ID | Unique identifier for a booking transaction record. | integer | Sales Transactions |
| order_number | Order Number | Sales order number associated with the booking transaction. | character varying | Sales Transactions |
| order_line_number | Order Line Number | Line item number within the sales order. | integer | Sales Transactions |
| date_key | Booking Date Key | Reference to the date dimension identifying when the booking was recorded for reporting. | integer | Time |
| customer_key | Customer Key | Reference to the customer dimension identifying the customer associated with the booking. | integer | Customers |
| product_key | Product Key | Reference to the product dimension identifying the product or offer included in the booking. | integer | Products |
| partner_key | Partner Key | Reference to the partner dimension identifying the partner involved in the booking. | integer | Partners |
| geography_key | Geography Key | Reference to the geography dimension identifying the sales geography associated with the booking. | integer | Geography |
| sales_rep_key | Sales Representative Key | Reference to the sales representative dimension identifying the seller associated with the booking. | integer | Sales Organization |
| contract_key | Contract Key | Reference to the contract dimension identifying the contract terms associated with the booking. | integer | Contracts |
| booking_type | Booking Type | Indicates whether the booking is a new sale or a renewal. | character varying | Sales Transactions |
| is_renewal | Renewal Indicator | Flag indicating whether the booking is a renewal transaction. | integer | Sales Transactions |
| quantity | Quantity | Number of units, licenses, or items included in the booking line. | integer | Sales Transactions |
| unit_list_price_usd | Unit List Price USD | Standard list price per unit in US dollars before discounts. | numeric | Pricing |
| discount_pct | Discount Percentage | Discount rate applied to the list price for the booking line. | numeric | Pricing |
| booking_amount_usd | Booking Amount USD | Total booked amount in US dollars for the transaction line after pricing adjustments. | numeric | Revenue Metrics |
| acv_usd | Annual Contract Value USD | Annualized contract value of the booking in US dollars. | numeric | Revenue Metrics |
| tcv_usd | Total Contract Value USD | Total contract value of the booking in US dollars across the full contract term. | numeric | Revenue Metrics |

---

## Relationship Context

| Parent Table | Child Table | Referenced Columns | Relationship Type |
| --- | --- | --- | --- |
| dim_contract | fact_bookings | contract_key | One-to-Many |
| dim_customer | fact_bookings | customer_key | One-to-Many |
| dim_date | fact_bookings | date_key | One-to-Many |
| dim_geography | fact_bookings | geography_key | One-to-Many |
| dim_partner | fact_bookings | partner_key | One-to-Many |
| dim_product | fact_bookings | product_key | One-to-Many |
| dim_sales_rep | fact_bookings | sales_rep_key | One-to-Many |