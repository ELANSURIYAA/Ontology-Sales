---
title: Total Booking Amount USD
type: measure
description: Total booked sales amount in US dollars after pricing and discount adjustments
resource: measures
tags: [okf, measure, revenue, booking-amount, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total Booking Amount USD

## Business Definition

Total Booking Amount USD measures the total booked sales amount in US dollars after pricing and discount adjustments. This is the primary revenue metric for booking performance, representing the actual revenue value of completed booking transactions.

This measure is essential for tracking sales performance, revenue trends, and financial results across all business dimensions.

---

## Formula

```sql
SUM(bookings.booking_amount_usd)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Base Field**: bookings.booking_amount_usd

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Total booking amount by customer, segment, industry
- [Products](../entities/products.md) — Total booking amount by product, family, technology domain
- [Partners](../entities/partners.md) — Total booking amount by partner, type, tier
- [Geographies](../entities/geographies.md) — Total booking amount by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Total booking amount by sales rep, team, role
- [Contracts](../entities/contracts.md) — Total booking amount by contract type, term
- [Dates](../entities/dates.md) — Total booking amount by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Revenue Tracking

Track overall revenue performance:
- Monitor daily, weekly, monthly, quarterly, and yearly booking revenue
- Track revenue trends over time
- Compare actual revenue against targets and forecasts

### Performance Analysis

Analyze performance across dimensions:
- Identify top-performing customers, products, partners, and sales representatives
- Compare revenue performance across geographies
- Evaluate segment and industry performance

### Revenue Mix Analysis

Analyze revenue composition:
- Compare revenue across product families and technology domains
- Evaluate channel mix and partner contribution
- Analyze customer segment revenue distribution

### Growth Analysis

Measure revenue growth:
- Calculate year-over-year and quarter-over-quarter growth rates
- Track revenue momentum and velocity
- Identify growth drivers and opportunities

---

## Related Measures

- [Total ACV USD](total-acv-usd.md) — Total annual contract value
- [Total TCV USD](total-tcv-usd.md) — Total contract value
- [Renewal Booking Amount USD](renewal-booking-amount-usd.md) — Renewal revenue
- [Net New Booking Amount USD](net-new-booking-amount-usd.md) — Net new revenue
- [Average Booking Value USD](average-booking-value-usd.md) — Average booking value
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Total Booking Amount

```sql
SELECT SUM(booking_amount_usd) AS total_booking_amount_usd
FROM bookings
```

### Booking Amount by Customer Segment

```sql
SELECT 
    customers.segment,
    SUM(bookings.booking_amount_usd) AS total_booking_amount_usd
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
ORDER BY total_booking_amount_usd DESC
```

### Booking Amount Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.booking_amount_usd) AS total_booking_amount_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Booking Amount — Total booked sales amount after pricing and discounts
- Revenue — Financial value of sales transactions
- Sales Performance — Effectiveness of sales activities

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: total_booking_amount_usd
- **Measure Type**: Revenue
- **Aggregation**: SUM
- **Base Entity**: bookings
- **Base Field**: booking_amount_usd
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
