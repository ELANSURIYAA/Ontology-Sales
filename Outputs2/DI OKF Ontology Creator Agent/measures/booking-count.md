---
title: Booking Count
type: measure
description: Count of booking transaction records
resource: measures
tags: [okf, measure, volume, count, bookings]
timestamp: 2026-07-28T00:00:00Z
---

# Booking Count

## Business Definition

Booking Count measures the total number of booking transaction records. This metric provides a fundamental count of sales activity and transaction volume, independent of financial value or quantity.

This measure is essential for tracking sales activity levels, conversion rates, and transaction velocity across all business dimensions.

---

## Formula

```sql
COUNT(bookings.booking_id)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: COUNT

**Base Field**: bookings.booking_id

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Booking count by customer, segment, industry
- [Products](../entities/products.md) — Booking count by product, family, technology domain
- [Partners](../entities/partners.md) — Booking count by partner, type, tier
- [Geographies](../entities/geographies.md) — Booking count by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Booking count by sales rep, team, role
- [Contracts](../entities/contracts.md) — Booking count by contract type, term
- [Dates](../entities/dates.md) — Booking count by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Sales Activity Tracking

Track overall sales activity levels:
- Monitor daily, weekly, or monthly booking transaction volumes
- Identify trends in sales activity
- Compare activity levels across time periods

### Conversion Analysis

Measure conversion rates:
- Calculate opportunity-to-booking conversion rates
- Track quote-to-booking conversion rates
- Analyze pipeline conversion efficiency

### Productivity Analysis

Measure sales productivity:
- Calculate average bookings per sales representative
- Track bookings per customer
- Measure partner transaction volumes

### Segmentation Analysis

Compare transaction volumes across segments:
- Analyze booking counts by customer segment
- Compare product booking frequencies
- Evaluate geographic transaction distribution

---

## Related Measures

- [Distinct Order Count](distinct-order-count.md) — Count of unique orders
- [Total Booking Amount USD](total-booking-amount-usd.md) — Total revenue from bookings
- [Average Booking Value USD](average-booking-value-usd.md) — Average value per booking

---

## Calculation Examples

### Total Booking Count

```sql
SELECT COUNT(booking_id) AS booking_count
FROM bookings
```

### Booking Count by Customer Segment

```sql
SELECT 
    customers.segment,
    COUNT(bookings.booking_id) AS booking_count
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
```

### Booking Count Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    COUNT(bookings.booking_id) AS booking_count
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Transaction Volume — Total number of transactions
- Sales Activity — Level of sales engagement and execution

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: booking_count
- **Measure Type**: Volume
- **Aggregation**: COUNT
- **Base Entity**: bookings
- **Base Field**: booking_id
- **SQL Dialect**: ANSI_SQL
