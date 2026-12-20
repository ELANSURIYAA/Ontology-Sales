---
title: Sales Bookings and Revenue Analytics
type: domain
description: Business domain for sales bookings and revenue analytics across completed booking transactions
resource: domains
tags: [okf, domain, sales, bookings, revenue, analytics]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Bookings and Revenue Analytics

## Business Description

The Sales Bookings and Revenue Analytics domain encompasses the complete lifecycle of sales booking transactions and their associated financial measures. This domain captures completed booking transactions across multiple business dimensions including customers, products, partners, geographies, sales representatives, contracts, and reporting periods.

The domain enables comprehensive analysis of booking performance, revenue metrics, renewal behavior, pricing strategies, and sales effectiveness across the organization.

---

## Business Purpose

This domain serves the following business purposes:

1. **Revenue Tracking** — Monitor and analyze booking amounts, annual contract value (ACV), and total contract value (TCV)
2. **Sales Performance Management** — Evaluate sales representative and team effectiveness
3. **Customer Analytics** — Analyze booking patterns by customer segment, industry, and account tier
4. **Product Performance** — Track product and offer performance across technology domains and business entities
5. **Channel Analysis** — Assess partner effectiveness and route to market performance
6. **Geographic Analysis** — Compare booking performance across regions, theaters, and countries
7. **Renewal Management** — Monitor renewal rates and renewal revenue performance
8. **Pricing Strategy** — Analyze discount levels and average selling prices
9. **Contract Management** — Track contract types, terms, and coverage levels
10. **Time Series Analysis** — Analyze booking trends across fiscal periods, quarters, and years

---

## Related Entities

### Fact Entity

- [Bookings](../entities/bookings.md) — Central fact entity capturing individual completed sales booking transactions

### Dimension Entities

- [Customers](../entities/customers.md) — Organizations that place orders
- [Products](../entities/products.md) — Products and offers sold to customers
- [Partners](../entities/partners.md) — Direct and indirect sales partners
- [Geographies](../entities/geographies.md) — Geographic sales territories
- [Sales Representatives](../entities/sales-representatives.md) — Sales persons managing customer relationships
- [Contracts](../entities/contracts.md) — Commercial agreements and service coverage terms
- [Dates](../entities/dates.md) — Calendar and fiscal time attributes

---

## Related Measures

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

## Related Relationships

- [Bookings to Contracts](../relationships/bookings-to-contracts.md)
- [Bookings to Customers](../relationships/bookings-to-customers.md)
- [Bookings to Dates](../relationships/bookings-to-dates.md)
- [Bookings to Geographies](../relationships/bookings-to-geographies.md)
- [Bookings to Partners](../relationships/bookings-to-partners.md)
- [Bookings to Products](../relationships/bookings-to-products.md)
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md)

---

## Key Business Concepts

### Financial Concepts

- [ACV](../glossary/acv.md) — Annual Contract Value
- [TCV](../glossary/tcv.md) — Total Contract Value
- Booking Amount — Total booked sales amount after pricing and discounts
- Discount Percentage — Discount applied to list price

### Transaction Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- [Renewal](../glossary/renewal.md) — Contract renewal transaction
- [Net New Business](../glossary/net-new-business.md) — New customer acquisition transaction
- Order Number — Sales order identifier
- Order Line Number — Line item within sales order

### Channel Concepts

- [Route to Market](../glossary/route-to-market.md) — Sales channel path
- Partner Type — Classification of sales partners
- Partner Tier — Partner program level

### Time Concepts

- [Fiscal Period](../glossary/fiscal-period.md) — Fiscal reporting period
- Booking Date — Date of booking transaction
- Fiscal Year — Financial reporting year
- Fiscal Quarter — Financial reporting quarter

---

## Analytical Use Cases

### Revenue Analysis

Analyze booking amounts, ACV, and TCV across:
- Customer segments and industries
- Product families and technology domains
- Geographic regions and countries
- Fiscal periods and quarters
- Sales teams and representatives

### Renewal Analysis

Track renewal performance including:
- Renewal booking amounts vs. net new
- Renewal rates by customer segment
- Contract renewal patterns
- Auto-renewal adoption

### Product Performance

Evaluate product success through:
- Booking amounts by product family
- Quantity sold by offer type
- Average selling prices by technology domain
- Discount levels by business entity

### Channel Effectiveness

Assess partner and channel performance:
- Booking amounts by partner type
- Route to market effectiveness
- Partner tier performance
- Direct vs. indirect channel mix

### Sales Performance

Measure sales effectiveness:
- Booking amounts by sales representative
- Average booking value by sales team
- Win rates and deal sizes
- Segment coverage effectiveness

---

## Data Lineage

**Source System**: quotetobooking

**Primary Tables**:
- quotetobooking.fact_bookings (Fact)
- quotetobooking.dim_customer (Dimension)
- quotetobooking.dim_product (Dimension)
- quotetobooking.dim_partner (Dimension)
- quotetobooking.dim_geography (Dimension)
- quotetobooking.dim_sales_rep (Dimension)
- quotetobooking.dim_contract (Dimension)
- quotetobooking.dim_date (Dimension)

---

## Semantic Links

- [Domain Index](index.md)
- [Entities Index](../entities/index.md)
- [Relationships Index](../relationships/index.md)
- [Measures Index](../measures/index.md)
- [Glossary Index](../glossary/index.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Domain Name**: sales_bookings_and_revenue_analytics
- **Version**: 0.1
- **Grain**: Booking Transaction
- **Entity Count**: 8 (1 fact, 7 dimensions)
- **Relationship Count**: 7
- **Measure Count**: 11
- **Source System**: quotetobooking
