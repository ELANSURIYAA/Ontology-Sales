---
title: Sales Bookings and Revenue Analytics Knowledge Bundle
type: index
description: Root index for the sales bookings and revenue analytics OKF knowledge bundle
resource: knowledge_bundle
tags: [okf, sales, bookings, revenue, analytics, index]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Bookings and Revenue Analytics Knowledge Bundle

## Overview

This knowledge bundle contains the complete semantic model for sales bookings and revenue analytics. It captures completed booking transactions across customers, products, partners, geographies, sales representatives, contracts, and reporting periods.

---

## Purpose

Use this semantic model for sales booking and revenue analysis. Booking transactions are represented at the booking transaction grain in the bookings dataset. Use booking date for time-based analysis and the defined metrics for booking amount, ACV, TCV, quantity, discount, renewal, and order analysis.

---

## Knowledge Bundle Structure

### Core Navigation

- [Semantic Summary](./semantic_summary.md) - High-level semantic model overview
- [Metrics](./metrics.md) - Complete metrics catalog

---

### Business Domains

- [Domains Index](./domains/index.md)
  - [Sales Analytics](./domains/sales-analytics.md)
  - [Revenue Management](./domains/revenue-management.md)
  - [Customer Management](./domains/customer-management.md)
  - [Product Management](./domains/product-management.md)
  - [Partner Management](./domains/partner-management.md)
  - [Geography Management](./domains/geography-management.md)
  - [Sales Operations](./domains/sales-operations.md)
  - [Contract Management](./domains/contract-management.md)
  - [Time Intelligence](./domains/time-intelligence.md)

---

### Business Entities

- [Entities Index](./entities/index.md)
  - [Booking Transaction](./entities/booking-transaction.md)
  - [Customer](./entities/customer.md)
  - [Product](./entities/product.md)
  - [Partner](./entities/partner.md)
  - [Geography](./entities/geography.md)
  - [Sales Representative](./entities/sales-representative.md)
  - [Contract](./entities/contract.md)
  - [Date](./entities/date.md)

---

### Relationships

- [Relationships Index](./relationships/index.md)
  - [Bookings to Contracts](./relationships/bookings-to-contracts.md)
  - [Bookings to Customers](./relationships/bookings-to-customers.md)
  - [Bookings to Dates](./relationships/bookings-to-dates.md)
  - [Bookings to Geographies](./relationships/bookings-to-geographies.md)
  - [Bookings to Partners](./relationships/bookings-to-partners.md)
  - [Bookings to Products](./relationships/bookings-to-products.md)
  - [Bookings to Sales Representatives](./relationships/bookings-to-sales-representatives.md)

---

### Measures

- [Measures Index](./measures/index.md)
  - [Booking Count](./measures/booking-count.md)
  - [Distinct Order Count](./measures/distinct-order-count.md)
  - [Total Quantity](./measures/total-quantity.md)
  - [Total Booking Amount USD](./measures/total-booking-amount-usd.md)
  - [Total ACV USD](./measures/total-acv-usd.md)
  - [Total TCV USD](./measures/total-tcv-usd.md)
  - [Average Discount Pct](./measures/average-discount-pct.md)
  - [Average Selling Price USD](./measures/average-selling-price-usd.md)
  - [Renewal Booking Amount USD](./measures/renewal-booking-amount-usd.md)
  - [Net New Booking Amount USD](./measures/net-new-booking-amount-usd.md)
  - [Average Booking Value USD](./measures/average-booking-value-usd.md)

---

### Business Glossary

- [Glossary Index](./glossary/index.md)
  - [ACV](./glossary/acv.md)
  - [TCV](./glossary/tcv.md)
  - [Booking Transaction](./glossary/booking-transaction.md)
  - [Renewal](./glossary/renewal.md)
  - [Net New Business](./glossary/net-new-business.md)
  - [Route to Market](./glossary/route-to-market.md)
  - [Fiscal Period](./glossary/fiscal-period.md)
  - [Theater](./glossary/theater.md)
  - [Account Tier](./glossary/account-tier.md)
  - [Coverage Level](./glossary/coverage-level.md)

---

## Metadata

- **Version**: 0.1
- **Model Name**: sales_bookings_and_revenue_analytics
- **Generated**: 2026-07-28T00:00:00Z
- **Source System**: quotetobooking
- **Primary Grain**: Booking Transaction

---

## Usage Guidelines

1. Start with the [Semantic Summary](./semantic_summary.md) for an overview
2. Review [Domains](./domains/index.md) to understand business areas
3. Explore [Entities](./entities/index.md) for data structures
4. Understand [Relationships](./relationships/index.md) for data connections
5. Use [Measures](./measures/index.md) for analytical calculations
6. Reference [Glossary](./glossary/index.md) for business terminology

---

## Validation Status

✅ YAML Frontmatter Valid  
✅ All Documents Generated  
✅ All Cross-links Valid  
✅ No Orphan Documents  
✅ OKF Compliant
