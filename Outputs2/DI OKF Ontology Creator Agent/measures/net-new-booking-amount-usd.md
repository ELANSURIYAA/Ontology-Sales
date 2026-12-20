---
title: Net New Booking Amount USD
type: measure
description: Total booked sales amount in US dollars for non-renewal transactions
resource: measures
tags: [okf, measure, revenue, net-new, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Net New Booking Amount USD

## Business Definition

Net New Booking Amount USD measures the total booked sales amount in US dollars for non-renewal transactions. This metric isolates revenue from new customer acquisition and expansion, providing visibility into new business growth.

This measure is essential for tracking new business revenue, evaluating customer acquisition performance, and understanding the balance between renewal and new business revenue.

---

## Formula

```sql
SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Condition**: is_renewal = 0

**Base Field**: bookings.booking_amount_usd

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Net new booking amount by customer, segment, industry
- [Products](../entities/products.md) — Net new booking amount by product, family, technology domain
- [Partners](../entities/partners.md) — Net new booking amount by partner, type, tier
- [Geographies](../entities/geographies.md) — Net new booking amount by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Net new booking amount by sales rep, team, role
- [Contracts](../entities/contracts.md) — Net new booking amount by contract type, term
- [Dates](../entities/dates.md) — Net new booking amount by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### New Business Revenue Tracking

Track new business revenue performance:
- Monitor net new booking amounts over time
- Compare net new revenue against targets
- Track new business growth trends

### Customer Acquisition Analysis

Analyze customer acquisition:
- Identify new customer revenue
- Track customer acquisition by segment
- Evaluate customer acquisition effectiveness

### Revenue Mix Analysis

Analyze revenue composition:
- Compare net new vs. renewal booking amounts
- Track net new revenue as percentage of total revenue
- Evaluate revenue mix trends and balance

### Growth Strategy Evaluation

Evaluate growth strategy effectiveness:
- Compare net new revenue across products
- Analyze new business performance by sales representative
- Evaluate customer acquisition program effectiveness

---

## Related Measures

- [Renewal Booking Amount USD](renewal-booking-amount-usd.md) — Renewal revenue
- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total ACV USD](total-acv-usd.md) — Total annual contract value
- [Total TCV USD](total-tcv-usd.md) — Total contract value
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Total Net New Booking Amount

```sql
SELECT 
    SUM(CASE WHEN is_renewal = 0 THEN booking_amount_usd ELSE 0 END) AS net_new_booking_amount_usd
FROM bookings
```

### Net New Booking Amount by Product Family

```sql
SELECT 
    products.product_family,
    SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END) AS net_new_booking_amount_usd
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_family
ORDER BY net_new_booking_amount_usd DESC
```

### Net New vs. Renewal Revenue Mix

```sql
SELECT 
    dates.fiscal_quarter,
    SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END) AS net_new_booking_amount_usd,
    SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END) AS renewal_booking_amount_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_quarter
ORDER BY dates.fiscal_quarter
```

---

## Related Concepts

- [Net New Business](../glossary/net-new-business.md) — New customer acquisition transaction
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Customer Acquisition — Process of acquiring new customers
- New Business Revenue — Revenue from new customer acquisition

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Net New Business Glossary](../glossary/net-new-business.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: net_new_booking_amount_usd
- **Measure Type**: Revenue
- **Aggregation**: SUM
- **Condition**: is_renewal = 0
- **Base Entity**: bookings
- **Base Field**: booking_amount_usd
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
