---
title: Bookings
type: entity
description: Central fact entity capturing individual completed sales booking transactions
resource: entities
tags: [okf, entity, fact, bookings, transactions]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings

## Business Definition

The Bookings entity captures individual completed sales booking transactions and their associated financial measures, quantities, renewal status, and links to related business dimensions. This is the central fact entity in the sales bookings and revenue analytics semantic model, representing the booking transaction grain.

Each booking record represents a completed sales transaction with associated order information, financial metrics (booking amount, ACV, TCV), quantity, pricing, discount information, and foreign key relationships to customer, product, partner, geography, sales representative, contract, and date dimensions.

---

## Technical Mapping

**Source Table**: quotetobooking.fact_bookings

**Source Columns**:
- booking_id
- order_number
- order_line_number
- date_key
- customer_key
- product_key
- partner_key
- geography_key
- sales_rep_key
- contract_key
- booking_type
- is_renewal
- quantity
- unit_list_price_usd
- discount_pct
- booking_amount_usd
- acv_usd
- tcv_usd

---

## Attributes

### Identifiers

- **booking_id** — Unique identifier for an individual booking transaction record
- **order_number** — Sales order number associated with the booking transaction
- **order_line_number** — Line number within the sales order representing the booked item or service

### Foreign Keys

- **date_key** — Foreign key linking the booking transaction to the reporting date dimension
- **customer_key** — Foreign key linking the booking transaction to the customer dimension
- **product_key** — Foreign key linking the booking transaction to the product dimension
- **partner_key** — Foreign key linking the booking transaction to the partner dimension
- **geography_key** — Foreign key linking the booking transaction to the geography dimension
- **sales_rep_key** — Foreign key linking the booking transaction to the sales representative dimension
- **contract_key** — Foreign key linking the booking transaction to the contract dimension

### Descriptive Attributes

- **booking_type** — Type of booking event, such as new business or renewal
- **is_renewal** — Indicator showing whether the booking transaction is a renewal

### Quantity Attributes

- **quantity** — Number of units, licenses, or services booked in the transaction

### Pricing Attributes

- **unit_list_price_usd** — Standard list price per unit in US dollars before discounts
- **discount_pct** — Discount applied to the booked item or service, stored as a fractional percentage of list price

### Financial Attributes

- **booking_amount_usd** — Total booked sales amount in US dollars after pricing and discount adjustments
- **acv_usd** — Annualized contract value of the booking in US dollars
- **tcv_usd** — Total contract value of the booking over the full contract term in US dollars

---

## Primary Keys

- **booking_id**

---

## Foreign Keys

- **date_key** → [Dates](dates.md)
- **customer_key** → [Customers](customers.md)
- **product_key** → [Products](products.md)
- **partner_key** → [Partners](partners.md)
- **geography_key** → [Geographies](geographies.md)
- **sales_rep_key** → [Sales Representatives](sales-representatives.md)
- **contract_key** → [Contracts](contracts.md)

---

## Relationships

- [Bookings to Contracts](../relationships/bookings-to-contracts.md) — Many-to-one relationship to Contracts
- [Bookings to Customers](../relationships/bookings-to-customers.md) — Many-to-one relationship to Customers
- [Bookings to Dates](../relationships/bookings-to-dates.md) — Many-to-one relationship to Dates
- [Bookings to Geographies](../relationships/bookings-to-geographies.md) — Many-to-one relationship to Geographies
- [Bookings to Partners](../relationships/bookings-to-partners.md) — Many-to-one relationship to Partners
- [Bookings to Products](../relationships/bookings-to-products.md) — Many-to-one relationship to Products
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) — Many-to-one relationship to Sales Representatives

---

## Measures

All business measures in the semantic model are calculated from the Bookings entity:

### Volume Measures

- [Booking Count](../measures/booking-count.md) — Count of booking transaction records
- [Distinct Order Count](../measures/distinct-order-count.md) — Count of distinct sales orders
- [Total Quantity](../measures/total-quantity.md) — Total units, licenses, or services booked

### Revenue Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booked sales amount
- [Total ACV USD](../measures/total-acv-usd.md) — Total annual contract value
- [Total TCV USD](../measures/total-tcv-usd.md) — Total contract value
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Total renewal revenue
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Total new business revenue

### Average Measures

- [Average Discount Pct](../measures/average-discount-pct.md) — Average discount applied
- [Average Selling Price USD](../measures/average-selling-price-usd.md) — Average revenue per unit
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value per transaction

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- [ACV](../glossary/acv.md) — Annual Contract Value
- [TCV](../glossary/tcv.md) — Total Contract Value
- [Renewal](../glossary/renewal.md) — Contract renewal transaction
- [Net New Business](../glossary/net-new-business.md) — New customer acquisition transaction

---

## Business Rules

1. **Unique Booking Identifier**: Each booking transaction must have a unique booking_id
2. **Required Foreign Keys**: All foreign keys (date_key, customer_key, product_key, partner_key, geography_key, sales_rep_key, contract_key) must reference valid dimension records
3. **Renewal Flag**: The is_renewal indicator must be set to 1 for renewal transactions and 0 for net new business
4. **Financial Consistency**: booking_amount_usd should equal (quantity × unit_list_price_usd × (1 - discount_pct))
5. **ACV Calculation**: acv_usd represents the annualized value of the booking
6. **TCV Calculation**: tcv_usd represents the total value over the full contract term
7. **Positive Values**: quantity, unit_list_price_usd, booking_amount_usd, acv_usd, and tcv_usd must be non-negative
8. **Discount Range**: discount_pct must be between 0 and 1 (0% to 100%)
9. **Order Line Uniqueness**: The combination of order_number and order_line_number should be unique within the bookings dataset

---

## Usage Guidelines

### Time-Based Analysis

Use the date_key foreign key to join to the [Dates](dates.md) dimension for time-based analysis:
- Analyze bookings by fiscal year, fiscal quarter, or fiscal period
- Track booking trends over time
- Compare year-over-year or quarter-over-quarter performance

### Dimensional Analysis

Use the foreign keys to analyze bookings across multiple dimensions:
- Customer segment, industry, and account tier
- Product family, technology domain, and offer type
- Partner type, tier, and route to market
- Geographic region, theater, and country
- Sales representative, role, and team
- Contract type, term, and coverage level

### Renewal Analysis

Use the is_renewal indicator to separate renewal and net new business:
- Calculate renewal rates
- Compare renewal vs. net new revenue
- Track renewal booking trends

### Pricing Analysis

Use pricing and discount attributes to analyze pricing strategies:
- Monitor average discount percentages
- Track average selling prices
- Analyze price realization

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Relationships Index](../relationships/index.md)
- [Measures Index](../measures/index.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: bookings
- **Entity Type**: Fact
- **Grain**: Booking Transaction
- **Primary Key**: booking_id
- **Foreign Key Count**: 7
- **Attribute Count**: 18
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.fact_bookings
