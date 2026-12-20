---
title: Total ACV USD
type: measure
description: Total annual contract value in US dollars
resource: measures
tags: [okf, measure, revenue, acv, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total ACV USD

## Business Definition

Total ACV USD measures the total annual contract value in US dollars across all booking transactions. ACV represents the annualized value of bookings, providing a normalized view of contract value independent of contract term length.

This measure is essential for tracking recurring revenue, subscription performance, and annualized revenue trends.

---

## Formula

```sql
SUM(bookings.acv_usd)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Base Field**: bookings.acv_usd

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Total ACV by customer, segment, industry
- [Products](../entities/products.md) — Total ACV by product, family, technology domain
- [Partners](../entities/partners.md) — Total ACV by partner, type, tier
- [Geographies](../entities/geographies.md) — Total ACV by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Total ACV by sales rep, team, role
- [Contracts](../entities/contracts.md) — Total ACV by contract type, term
- [Dates](../entities/dates.md) — Total ACV by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Recurring Revenue Tracking

Track annualized recurring revenue:
- Monitor total ACV trends over time
- Track subscription and recurring revenue performance
- Compare ACV against targets and forecasts

### Subscription Performance

Analyze subscription business performance:
- Track ACV for SaaS and subscription products
- Evaluate subscription growth rates
- Monitor subscription retention and expansion

### Contract Value Analysis

Analyze contract value independent of term:
- Compare annualized value across different contract terms
- Normalize multi-year contracts to annual values
- Evaluate contract profitability on annual basis

### Customer Lifetime Value

Support customer lifetime value analysis:
- Track ACV per customer over time
- Analyze customer expansion and contraction
- Evaluate customer retention based on ACV

---

## Related Measures

- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total TCV USD](total-tcv-usd.md) — Total contract value
- [Renewal Booking Amount USD](renewal-booking-amount-usd.md) — Renewal revenue
- [Net New Booking Amount USD](net-new-booking-amount-usd.md) — Net new revenue
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Total ACV

```sql
SELECT SUM(acv_usd) AS total_acv_usd
FROM bookings
```

### ACV by Product Family

```sql
SELECT 
    products.product_family,
    SUM(bookings.acv_usd) AS total_acv_usd
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_family
ORDER BY total_acv_usd DESC
```

### ACV Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.acv_usd) AS total_acv_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [ACV](../glossary/acv.md) — Annual Contract Value
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Recurring Revenue — Revenue that repeats on regular basis
- Subscription Revenue — Revenue from subscription-based offerings

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [ACV Glossary](../glossary/acv.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: total_acv_usd
- **Measure Type**: Revenue
- **Aggregation**: SUM
- **Base Entity**: bookings
- **Base Field**: acv_usd
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
