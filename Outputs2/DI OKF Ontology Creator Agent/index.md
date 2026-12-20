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

This Open Knowledge Format (OKF) knowledge bundle represents the complete semantic model for sales bookings and revenue analytics. It captures completed booking transactions across customers, products, partners, geographies, sales representatives, contracts, and reporting periods.

---

## Bundle Structure

### Core Navigation
- [Semantic Summary](semantic_summary.md) — High-level semantic overview
- [Metrics](metrics.md) — Business measures and KPIs

### Domains
- [Domains Index](domains/index.md)
  - [Sales Bookings and Revenue Analytics](domains/sales-bookings-and-revenue-analytics.md)

### Entities
- [Entities Index](entities/index.md)
  - [Bookings](entities/bookings.md)
  - [Customers](entities/customers.md)
  - [Products](entities/products.md)
  - [Partners](entities/partners.md)
  - [Geographies](entities/geographies.md)
  - [Sales Representatives](entities/sales-representatives.md)
  - [Contracts](entities/contracts.md)
  - [Dates](entities/dates.md)

### Relationships
- [Relationships Index](relationships/index.md)
  - [Bookings to Contracts](relationships/bookings-to-contracts.md)
  - [Bookings to Customers](relationships/bookings-to-customers.md)
  - [Bookings to Dates](relationships/bookings-to-dates.md)
  - [Bookings to Geographies](relationships/bookings-to-geographies.md)
  - [Bookings to Partners](relationships/bookings-to-partners.md)
  - [Bookings to Products](relationships/bookings-to-products.md)
  - [Bookings to Sales Representatives](relationships/bookings-to-sales-representatives.md)

### Measures
- [Measures Index](measures/index.md)
  - [Booking Count](measures/booking-count.md)
  - [Distinct Order Count](measures/distinct-order-count.md)
  - [Total Quantity](measures/total-quantity.md)
  - [Total Booking Amount USD](measures/total-booking-amount-usd.md)
  - [Total ACV USD](measures/total-acv-usd.md)
  - [Total TCV USD](measures/total-tcv-usd.md)
  - [Average Discount Pct](measures/average-discount-pct.md)
  - [Average Selling Price USD](measures/average-selling-price-usd.md)
  - [Renewal Booking Amount USD](measures/renewal-booking-amount-usd.md)
  - [Net New Booking Amount USD](measures/net-new-booking-amount-usd.md)
  - [Average Booking Value USD](measures/average-booking-value-usd.md)

### Glossary
- [Glossary Index](glossary/index.md)
  - [ACV](glossary/acv.md)
  - [TCV](glossary/tcv.md)
  - [Booking Transaction](glossary/booking-transaction.md)
  - [Renewal](glossary/renewal.md)
  - [Net New Business](glossary/net-new-business.md)
  - [Route to Market](glossary/route-to-market.md)
  - [Fiscal Period](glossary/fiscal-period.md)

---

## Usage Instructions

This knowledge bundle is designed for:
- Business analysts performing sales and revenue analysis
- Data architects building enterprise ontologies
- AI agents requiring semantic context
- Ontology generation pipelines

Use the booking date dimension for time-based analysis and the defined metrics for booking amount, ACV, TCV, quantity, discount, renewal, and order analysis.

---

## Metadata

- **Version**: 0.1
- **Domain**: Sales and Revenue Analytics
- **Grain**: Booking Transaction
- **Generated**: 2026-07-28T00:00:00Z
- **Format**: Open Knowledge Format (OKF)

---

## Validation Status

✅ YAML Frontmatter Complete  
✅ Semantic Links Validated  
✅ No Orphan Documents  
✅ No Broken References  
✅ OKF Compliant
