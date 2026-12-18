# Business Glossary Data Dictionary

## Business Domain Context
Business domain context file `Inputs/Sales.txt` was not found in the repository. Business terminology and definitions below were inferred from the sales quote-to-booking schema metadata, table relationships, and profiling results.

# Table: quotetobooking.dim_contract

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_contract |
| Business Term | Contract Dimension |
| Business Definition | Reference table containing contract attributes used to classify bookings by contract structure, term, renewal behavior, and support coverage. |
| Business Category | Contracts |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| contract_key | Contract Key | Unique surrogate key identifying a contract record in the contract dimension. | integer | Contracts |
| contract_type | Contract Type | Type of customer contract or entitlement associated with the booking, such as subscription, support, or enterprise agreement. | character varying(40) | Contracts |
| term_months | Contract Term Months | Length of the contract term expressed in months. | integer | Contracts |
| auto_renew_flag | Auto Renew Flag | Indicator showing whether the contract is set to renew automatically at the end of its term. | character(1) | Contracts |
| coverage_level | Coverage Level | Service or support coverage level provided under the contract. | character varying(20) | Contracts |

---

# Table: quotetobooking.dim_customer

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_customer |
| Business Term | Customer Dimension |
| Business Definition | Reference table containing customer master attributes used to analyze bookings by account, segment, industry, and headquarters location. |
| Business Category | Customers |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| customer_key | Customer Key | Unique surrogate key identifying a customer record in the customer dimension. | integer | Customers |
| customer_id | Customer ID | Business identifier assigned to a customer account. | character varying(20) | Customers |
| customer_name | Customer Name | Official name of the customer account. | character varying(80) | Customers |
| segment | Customer Segment | Market segment to which the customer belongs, such as enterprise, service provider, or public sector. | character varying(30) | Customers |
| industry | Industry | Industry classification of the customer account. | character varying(40) | Customers |
| account_tier | Account Tier | Strategic importance or tier assigned to the customer account. | character varying(20) | Customers |
| hq_country | Headquarters Country | Country where the customer headquarters is located. | character varying(40) | Customers |
| hq_region | Headquarters Region | Broad geographic region of the customer headquarters. | character varying(20) | Customers |

---

# Table: quotetobooking.dim_date

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_date |
| Business Term | Date Dimension |
| Business Definition | Reference calendar table used to analyze bookings by calendar and fiscal time periods. |
| Business Category | Time |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| date_key | Date Key | Numeric surrogate key representing a specific calendar date. | integer | Time |
| full_date | Full Date | Actual calendar date represented by the date dimension record. | date | Time |
| month_name | Month Name | Name of the calendar month for the date. | character varying(12) | Time |
| calendar_year | Calendar Year | Four-digit calendar year of the date. | integer | Time |
| fiscal_year | Fiscal Year | Fiscal year label associated with the date. | character varying(6) | Time |
| fiscal_quarter | Fiscal Quarter | Fiscal quarter label associated with the date. | character varying(10) | Time |
| fiscal_period_seq | Fiscal Period Sequence | Sequential position of the fiscal period within the reporting cycle. | integer | Time |

---

# Table: quotetobooking.dim_geography

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_geography |
| Business Term | Geography Dimension |
| Business Definition | Reference table containing geographic attributes used to analyze bookings by regional sales structure and country. |
| Business Category | Geography |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| geography_key | Geography Key | Unique surrogate key identifying a geography record. | integer | Geography |
| region | Region | High-level geographic region used for reporting and sales analysis. | character varying(20) | Geography |
| theater | Theater | Intermediate sales geography or theater within a region. | character varying(30) | Geography |
| country | Country | Country associated with the geography record. | character varying(40) | Geography |

---

# Table: quotetobooking.dim_partner

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_partner |
| Business Term | Partner Dimension |
| Business Definition | Reference table containing channel partner attributes used to analyze bookings by partner identity, type, tier, and route to market. |
| Business Category | Partners |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| partner_key | Partner Key | Unique surrogate key identifying a partner record in the partner dimension. | integer | Partners |
| partner_id | Partner ID | Business identifier assigned to the partner. | character varying(20) | Partners |
| partner_name | Partner Name | Name of the channel partner involved in the sale. | character varying(60) | Partners |
| partner_type | Partner Type | Classification of the partner, such as distributor, reseller, systems integrator, or direct. | character varying(30) | Partners |
| partner_tier | Partner Tier | Program tier or accreditation level assigned to the partner. | character varying(30) | Partners |
| route_to_market | Route to Market | Sales route through which the booking was transacted, such as direct, reseller, or two-tier. | character varying(20) | Partners |

---

# Table: quotetobooking.dim_product

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_product |
| Business Term | Product Dimension |
| Business Definition | Reference table containing product catalog attributes used to analyze bookings by product, family, technology domain, offer type, and business entity. |
| Business Category | Products |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| product_key | Product Key | Unique surrogate key identifying a product record in the product dimension. | integer | Products |
| product_id | Product ID | Business identifier or SKU assigned to the product or offer. | character varying(30) | Products |
| product_name | Product Name | Business name of the product or commercial offer. | character varying(80) | Products |
| product_family | Product Family | Grouping of related products within the product portfolio. | character varying(30) | Products |
| technology_domain | Technology Domain | Technology area or solution domain to which the product belongs. | character varying(40) | Products |
| offer_type | Offer Type | Commercial offer model for the product, such as hardware, SaaS subscription, or software subscription. | character varying(30) | Products |
| business_entity | Business Entity | Internal business unit or portfolio grouping responsible for the product. | character varying(30) | Products |

---

# Table: quotetobooking.dim_sales_rep

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.dim_sales_rep |
| Business Term | Sales Representative Dimension |
| Business Definition | Reference table containing sales representative attributes used to analyze bookings by seller, role, team, and covered segment. |
| Business Category | Sales Organization |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| sales_rep_key | Sales Representative Key | Unique surrogate key identifying a sales representative record. | integer | Sales Organization |
| rep_id | Sales Representative ID | Business identifier assigned to the sales representative. | character varying(20) | Sales Organization |
| rep_name | Sales Representative Name | Full name of the sales representative associated with the booking. | character varying(60) | Sales Organization |
| sales_role | Sales Role | Job role or selling role performed by the sales representative. | character varying(40) | Sales Organization |
| sales_team | Sales Team | Sales team or organizational unit to which the sales representative belongs. | character varying(40) | Sales Organization |
| segment_covered | Covered Segment | Customer segment primarily covered by the sales representative. | character varying(30) | Sales Organization |

---

# Table: quotetobooking.fact_bookings

## Table Information

| Field | Value |
|--------|-------|
| Table Name | quotetobooking.fact_bookings |
| Business Term | Bookings Fact |
| Business Definition | Transaction table containing booked sales order line measures and foreign keys used to analyze revenue, contract value, quantity, and renewal activity across customers, products, partners, geography, dates, contracts, and sales representatives. |
| Business Category | Bookings |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| booking_id | Booking ID | Unique identifier for a booking transaction record. | integer | Bookings |
| order_number | Order Number | Sales order number associated with the booking. | character varying(20) | Bookings |
| order_line_number | Order Line Number | Line number within the sales order associated with the booking. | integer | Bookings |
| date_key | Booking Date Key | Foreign key linking the booking to the date dimension. | integer | Time |
| customer_key | Customer Key | Foreign key linking the booking to the customer dimension. | integer | Customers |
| product_key | Product Key | Foreign key linking the booking to the product dimension. | integer | Products |
| partner_key | Partner Key | Foreign key linking the booking to the partner dimension. | integer | Partners |
| geography_key | Geography Key | Foreign key linking the booking to the geography dimension. | integer | Geography |
| sales_rep_key | Sales Representative Key | Foreign key linking the booking to the sales representative dimension. | integer | Sales Organization |
| contract_key | Contract Key | Foreign key linking the booking to the contract dimension. | integer | Contracts |
| booking_type | Booking Type | Classification of the booking event, such as new business or renewal. | character varying(15) | Bookings |
| is_renewal | Renewal Indicator | Indicator showing whether the booking is a renewal transaction. | integer | Bookings |
| quantity | Booked Quantity | Quantity of units, licenses, or subscriptions included in the booking line. | integer | Bookings |
| unit_list_price_usd | Unit List Price USD | Standard list price per unit in U.S. dollars before discounts. | numeric(12,2) | Pricing |
| discount_pct | Discount Percentage | Discount applied to the list price for the booking line, expressed as a percentage or decimal fraction. | numeric(5,2) | Pricing |
| booking_amount_usd | Booking Amount USD | Total booked amount for the transaction line in U.S. dollars after pricing adjustments. | numeric(14,2) | Revenue |
| acv_usd | Annual Contract Value USD | Annualized contract value of the booking in U.S. dollars. | numeric(14,2) | Revenue |
| tcv_usd | Total Contract Value USD | Total contract value of the booking in U.S. dollars across the full contract term. | numeric(14,2) | Revenue |
