---
title: Average Discount Pct
type: measure
description: Average discount applied to booked items or services as a fractional percentage
resource: measures
tags: [okf, measure, average, discount, pricing]
timestamp: 2026-07-28T00:00:00Z
---

# Average Discount Pct

## Business Definition

Average Discount Pct measures the average discount applied to booked items or services, stored as a fractional percentage of list price. This metric provides insight into pricing strategies, discount practices, and price realization across all booking transactions.

This measure is essential for monitoring pricing discipline, evaluating discount effectiveness, and optimizing pricing strategies.

---

## Formula

```sql
AVG(bookings.discount_pct)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: AVG

**Base Field**: bookings.discount_pct

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Average discount by customer, segment, industry
- [Products](../entities/products.md) — Average discount by product, family, technology domain
- [Partners](../entities/partners.md) — Average discount by partner, type, tier
- [Geographies](../entities/geographies.md) — Average discount by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Average discount by sales rep, team, role
- [Contracts](../entities/contracts.md) — Average discount by contract type, term
- [Dates](../entities/dates.md) — Average discount by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Pricing Discipline Monitoring

Monitor pricing and discount discipline:
- Track average discount levels over time
- Identify discount trends and patterns
- Compare actual discounts against pricing policies

### Discount Strategy Evaluation

Evaluate discount strategy effectiveness:
- Compare discount levels across customer segments
- Analyze discount impact on win rates
- Evaluate discount effectiveness by product

### Price Realization Analysis

Analyze price realization:
- Calculate effective pricing after discounts
- Track price realization trends
- Identify pricing improvement opportunities

### Competitive Analysis

Support competitive pricing analysis:
- Compare discount levels across geographies
- Analyze discount patterns by partner channel
- Evaluate competitive pricing pressure

---

## Related Measures

- [Average Selling Price USD](average-selling-price-usd.md) — Average revenue per unit
- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total Quantity](total-quantity.md) — Total units sold

---

## Calculation Examples

### Overall Average Discount

```sql
SELECT AVG(discount_pct) AS avg_discount_pct
FROM bookings
```

### Average Discount by Product Family

```sql
SELECT 
    products.product_family,
    AVG(bookings.discount_pct) AS avg_discount_pct
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_family
ORDER BY avg_discount_pct DESC
```

### Average Discount Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    AVG(bookings.discount_pct) AS avg_discount_pct
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Discount Percentage — Discount applied to list price
- Price Realization — Actual price achieved after discounts
- Pricing Strategy — Approach to pricing and discounting

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: average_discount_pct
- **Measure Type**: Average
- **Aggregation**: AVG
- **Base Entity**: bookings
- **Base Field**: discount_pct
- **Unit**: Fractional Percentage (0 to 1)
- **SQL Dialect**: ANSI_SQL
