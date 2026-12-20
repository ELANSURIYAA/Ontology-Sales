---
title: Semantic Summary
type: index
description: High-level semantic overview of the sales bookings and revenue analytics knowledge bundle
resource: knowledge_bundle
tags: [okf, semantic, summary, overview]
timestamp: 2026-07-28T00:00:00Z
---

# Semantic Summary

## Business Context

This semantic model supports sales bookings and revenue analytics for completed booking transactions. The model enables analysis across multiple business dimensions including customers, products, partners, geographies, sales representatives, contracts, and reporting periods.

---

## Semantic Architecture

### Core Business Domain

**Sales Bookings and Revenue Analytics**

The primary domain focuses on capturing and analyzing completed sales booking transactions and their associated financial measures, quantities, renewal status, and links to related business dimensions.

---

## Business Entities

### Fact Entity

**Bookings** — The central fact entity capturing individual completed sales booking transactions at the booking transaction grain.

### Dimension Entities

1. **Customers** — Organizations that place orders, including segment, industry, account tier, and headquarters location
2. **Products** — Products and offers sold to customers, including product family, technology domain, and offer type
3. **Partners** — Direct and indirect sales partners involved in fulfilling customer bookings
4. **Geographies** — Geographic sales territories used to analyze bookings by region, theater, and country
5. **Sales Representatives** — Sales persons responsible for managing customer relationships and booking transactions
6. **Contracts** — Commercial agreements or service coverage terms associated with bookings
7. **Dates** — Calendar and fiscal time attributes for analyzing bookings across reporting periods

---

## Key Relationships

The semantic model follows a star schema pattern with the Bookings fact entity at the center:

- Bookings → Contracts (many-to-one)
- Bookings → Customers (many-to-one)
- Bookings → Dates (many-to-one)
- Bookings → Geographies (many-to-one)
- Bookings → Partners (many-to-one)
- Bookings → Products (many-to-one)
- Bookings → Sales Representatives (many-to-one)

---

## Business Measures

### Volume Metrics
- Booking Count
- Distinct Order Count
- Total Quantity

### Revenue Metrics
- Total Booking Amount USD
- Total ACV USD
- Total TCV USD
- Renewal Booking Amount USD
- Net New Booking Amount USD

### Average Metrics
- Average Discount Pct
- Average Selling Price USD
- Average Booking Value USD

---

## Key Business Concepts

### Financial Concepts
- **ACV** — Annual Contract Value
- **TCV** — Total Contract Value
- **Booking Amount** — Total booked sales amount after pricing and discount adjustments

### Transaction Concepts
- **Booking Transaction** — Individual completed sales booking event
- **Renewal** — Booking transaction representing contract renewal
- **Net New Business** — Booking transaction representing new customer acquisition

### Channel Concepts
- **Route to Market** — Sales channel path through which products are sold
- **Partner Type** — Classification of sales partners (distributor, reseller, systems integrator, direct)

### Time Concepts
- **Fiscal Period** — Fiscal reporting period for financial and sales analysis
- **Booking Date** — Date when the booking transaction was completed

---

## Analytical Use Cases

This semantic model supports:

1. **Revenue Analysis** — Track booking amount, ACV, and TCV across dimensions
2. **Renewal Analysis** — Measure renewal vs. net new business performance
3. **Product Performance** — Analyze bookings by product family, technology domain, and offer type
4. **Customer Segmentation** — Evaluate bookings by customer segment, industry, and account tier
5. **Channel Analysis** — Assess partner performance and route to market effectiveness
6. **Geographic Analysis** — Compare bookings across regions, theaters, and countries
7. **Sales Performance** — Measure sales representative and team effectiveness
8. **Time Series Analysis** — Track booking trends across fiscal periods, quarters, and years
9. **Pricing Analysis** — Evaluate discount levels and average selling prices
10. **Contract Analysis** — Analyze contract types, terms, and coverage levels

---

## Data Lineage

**Source System**: quotetobooking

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

## Semantic Links

- [Domains Index](domains/index.md)
- [Entities Index](entities/index.md)
- [Relationships Index](relationships/index.md)
- [Measures Index](measures/index.md)
- [Glossary Index](glossary/index.md)

---

## Metadata

- **Model Name**: sales_bookings_and_revenue_analytics
- **Version**: 0.1
- **Grain**: Booking Transaction
- **Primary Fact**: Bookings
- **Dimension Count**: 7
- **Relationship Count**: 7
- **Measure Count**: 11
