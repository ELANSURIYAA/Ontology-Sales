---
title: Average Booking Value USD
type: measure
description: Average booking value in US dollars per distinct booking transaction
resource: measures
tags: [okf, measure, average, booking-value, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Average Booking Value USD

## Business Definition

Average Booking Value USD measures the average booking value in US dollars per distinct booking transaction. This calculated metric provides insight into typical deal sizes and transaction values across all booking transactions.

This measure is essential for tracking deal size trends, evaluating sales effectiveness, and understanding transaction value patterns.

---

## Formula

```sql
SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: CALCULATED

**Calculation**: Total Booking Amount USD divided by Booking Count

**Base Fields**: 
- bookings.booking_amount_usd
- bookings.booking_id

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Average booking value by customer, segment, industry
- [Products](../entities/products.md) — Average booking value by product, family, technology domain
- [Partners](../entities/partners.md) — Average booking value by partner, type, tier
- [Geographies](../entities/geographies.md) — Average booking value by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Average booking value by sales rep, team, role
- [Contracts](../entities/contracts.md) — Average booking value by contract type, term
- [Dates](../entities/dates.md) — Average booking value by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Deal Size Analysis

Analyze typical deal sizes:
- Track average booking values over time
- Compare deal sizes across customer segments
- Identify large vs. small deal patterns

### Sales Effectiveness

Evaluate sales effectiveness:
- Compare average booking values by sales representative
- Track sales representative deal size trends
- Identify high-value deal closers

### Market Segmentation

Analyze deal sizes by market:
- Compare average booking values across geographies
- Evaluate deal size patterns by industry
- Identify high-value market segments

### Product Value Analysis

Analyze product value:
- Compare average booking values by product family
- Track product deal size trends
- Evaluate product pricing and bundling effectiveness

---

## Related Measures

- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Booking Count](booking-count.md) — Count of bookings
- [Average Selling Price USD](average-selling-price-usd.md) — Average revenue per unit
- [Total ACV USD](total-acv-usd.md) — Total annual contract value

---

## Calculation Examples

### Overall Average Booking Value

```sql
SELECT 
    SUM(booking_amount_usd) / NULLIF(COUNT(DISTINCT booking_id), 0) AS avg_booking_value_usd
FROM bookings
```

### Average Booking Value by Customer Segment

```sql
SELECT 
    customers.segment,
    SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0) AS avg_booking_value_usd
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
ORDER BY avg_booking_value_usd DESC
```

### Average Booking Value Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0) AS avg_booking_value_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Deal Size — Value of individual sales transaction
- Transaction Value — Financial value of booking transaction
- Average Deal Value — Typical value of sales deals

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: average_booking_value_usd
- **Measure Type**: Average
- **Aggregation**: CALCULATED
- **Base Entity**: bookings
- **Base Fields**: booking_amount_usd, booking_id
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
