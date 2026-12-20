---
title: Semantic Summary
type: index
description: High-level semantic model overview for sales bookings and revenue analytics
resource: knowledge_bundle
tags: [okf, semantic, summary, overview, sales]
timestamp: 2026-07-28T00:00:00Z
---

# Semantic Summary

## Model Overview

**Model Name**: Sales Bookings and Revenue Analytics  
**Version**: 0.1  
**Primary Grain**: Booking Transaction  
**Source System**: quotetobooking

---

## Business Purpose

This semantic model supports sales booking and revenue analysis for completed booking transactions. It enables analysis across multiple business dimensions including customers, products, partners, geographies, sales representatives, contracts, and reporting periods.

---

## AI Context

Use this semantic model for sales booking and revenue analysis. Booking transactions are represented at the booking transaction grain in the bookings dataset. Use booking date for time-based analysis and the defined metrics for booking amount, ACV, TCV, quantity, discount, renewal, and order analysis.

---

## Business Domains

The semantic model spans 9 core business domains:

1. **[Sales Analytics](./domains/sales-analytics.md)** - Core sales booking transaction analysis
2. **[Revenue Management](./domains/revenue-management.md)** - Revenue recognition and financial metrics
3. **[Customer Management](./domains/customer-management.md)** - Customer segmentation and account management
4. **[Product Management](./domains/product-management.md)** - Product portfolio and offering management
5. **[Partner Management](./domains/partner-management.md)** - Channel partner and route-to-market management
6. **[Geography Management](./domains/geography-management.md)** - Geographic territory and regional analysis
7. **[Sales Operations](./domains/sales-operations.md)** - Sales team and representative performance
8. **[Contract Management](./domains/contract-management.md)** - Commercial agreements and service coverage
9. **[Time Intelligence](./domains/time-intelligence.md)** - Calendar and fiscal period analysis

---

## Core Entities

### Fact Entity

- **[Booking Transaction](./entities/booking-transaction.md)** - Individual completed sales booking transactions with financial measures

### Dimension Entities

- **[Customer](./entities/customer.md)** - Customer organizations placing orders
- **[Product](./entities/product.md)** - Products and service offerings sold
- **[Partner](./entities/partner.md)** - Sales channel partners
- **[Geography](./entities/geography.md)** - Geographic sales territories
- **[Sales Representative](./entities/sales-representative.md)** - Sales personnel
- **[Contract](./entities/contract.md)** - Commercial agreements and service terms
- **[Date](./entities/date.md)** - Calendar and fiscal time periods

---

## Key Relationships

The model implements a star schema with the following relationships:

- [Bookings → Contracts](./relationships/bookings-to-contracts.md) (many-to-one)
- [Bookings → Customers](./relationships/bookings-to-customers.md) (many-to-one)
- [Bookings → Dates](./relationships/bookings-to-dates.md) (many-to-one)
- [Bookings → Geographies](./relationships/bookings-to-geographies.md) (many-to-one)
- [Bookings → Partners](./relationships/bookings-to-partners.md) (many-to-one)
- [Bookings → Products](./relationships/bookings-to-products.md) (many-to-one)
- [Bookings → Sales Representatives](./relationships/bookings-to-sales-representatives.md) (many-to-one)

---

## Business Metrics

The model provides 11 core business metrics:

### Volume Metrics
- [Booking Count](./measures/booking-count.md) - Count of booking transactions
- [Distinct Order Count](./measures/distinct-order-count.md) - Count of distinct sales orders
- [Total Quantity](./measures/total-quantity.md) - Total units booked

### Revenue Metrics
- [Total Booking Amount USD](./measures/total-booking-amount-usd.md) - Total booked sales amount
- [Total ACV USD](./measures/total-acv-usd.md) - Total annual contract value
- [Total TCV USD](./measures/total-tcv-usd.md) - Total contract value

### Pricing Metrics
- [Average Discount Pct](./measures/average-discount-pct.md) - Average discount percentage
- [Average Selling Price USD](./measures/average-selling-price-usd.md) - Average revenue per unit
- [Average Booking Value USD](./measures/average-booking-value-usd.md) - Average booking value

### Business Type Metrics
- [Renewal Booking Amount USD](./measures/renewal-booking-amount-usd.md) - Renewal transaction revenue
- [Net New Booking Amount USD](./measures/net-new-booking-amount-usd.md) - New business revenue

---

## Key Business Concepts

Critical business terminology defined in the [Glossary](./glossary/index.md):

- **[ACV](./glossary/acv.md)** - Annual Contract Value
- **[TCV](./glossary/tcv.md)** - Total Contract Value
- **[Booking Transaction](./glossary/booking-transaction.md)** - Completed sales booking event
- **[Renewal](./glossary/renewal.md)** - Contract renewal transaction
- **[Net New Business](./glossary/net-new-business.md)** - Non-renewal sales
- **[Route to Market](./glossary/route-to-market.md)** - Sales channel path
- **[Fiscal Period](./glossary/fiscal-period.md)** - Financial reporting period
- **[Theater](./glossary/theater.md)** - Geographic sales territory grouping
- **[Account Tier](./glossary/account-tier.md)** - Customer strategic importance level
- **[Coverage Level](./glossary/coverage-level.md)** - Service support tier

---

## Data Lineage

**Source Schema**: quotetobooking  
**Fact Table**: quotetobooking.fact_bookings  
**Dimension Tables**:
- quotetobooking.dim_customer
- quotetobooking.dim_product
- quotetobooking.dim_partner
- quotetobooking.dim_geography
- quotetobooking.dim_sales_rep
- quotetobooking.dim_contract
- quotetobooking.dim_date

---

## Analytical Use Cases

This semantic model supports:

1. **Sales Performance Analysis** - Track booking volumes, revenue, and trends
2. **Customer Segmentation** - Analyze bookings by customer segment, industry, and tier
3. **Product Portfolio Analysis** - Evaluate product family and offer type performance
4. **Channel Performance** - Assess partner and route-to-market effectiveness
5. **Geographic Analysis** - Compare regional, theater, and country performance
6. **Sales Team Performance** - Measure sales representative and team productivity
7. **Contract Analysis** - Analyze contract types, terms, and renewal behavior
8. **Time-based Analysis** - Track performance across fiscal periods and calendar dates
9. **Pricing Analysis** - Evaluate discounting patterns and selling prices
10. **Renewal vs New Business** - Compare renewal and net new booking performance

---

## Navigation

- [← Back to Index](./index.md)
- [View All Domains →](./domains/index.md)
- [View All Entities →](./entities/index.md)
- [View All Relationships →](./relationships/index.md)
- [View All Measures →](./measures/index.md)
- [View Glossary →](./glossary/index.md)
