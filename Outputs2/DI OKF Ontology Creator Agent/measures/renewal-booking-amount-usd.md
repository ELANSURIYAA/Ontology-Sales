---
title: Renewal Booking Amount USD
type: measure
description: Total booked sales amount in US dollars for renewal transactions
resource: measures
tags: [okf, measure, revenue, renewal, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Renewal Booking Amount USD

## Business Definition

Renewal Booking Amount USD measures the total booked sales amount in US dollars for renewal transactions. This metric isolates revenue from contract renewals, providing visibility into customer retention and renewal performance.

This measure is essential for tracking renewal revenue, evaluating customer retention, and understanding the balance between renewal and new business revenue.

---

## Formula

```sql
SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Condition**: is_renewal = 1

**Base Field**: bookings.booking_amount_usd

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Renewal booking amount by customer, segment, industry
- [Products](../entities/products.md) — Renewal booking amount by product, family, technology domain
- [Partners](../entities/partners.md) — Renewal booking amount by partner, type, tier
- [Geographies](../entities/geographies.md) — Renewal booking amount by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Renewal booking amount by sales rep, team, role
- [Contracts](../entities/contracts.md) — Renewal booking amount by contract type, term
- [Dates](../entities/dates.md) — Renewal booking amount by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Renewal Revenue Tracking

Track renewal revenue performance:
- Monitor renewal booking amounts over time
- Compare renewal revenue against targets
- Track renewal revenue trends

### Customer Retention Analysis

Analyze customer retention:
- Calculate renewal rates based on renewal revenue
- Identify customers with high renewal revenue
- Track retention by customer segment

### Revenue Mix Analysis

Analyze revenue composition:
- Compare renewal vs. net new booking amounts
- Track renewal revenue as percentage of total revenue
- Evaluate revenue mix trends

### Renewal Strategy Evaluation

Evaluate renewal strategy effectiveness:
- Compare renewal revenue across products
- Analyze renewal performance by sales representative
- Evaluate renewal program effectiveness

---

## Related Measures

- [Net New Booking Amount USD](net-new-booking-amount-usd.md) — Net new business revenue
- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total ACV USD](total-acv-usd.md) — Total annual contract value
- [Total TCV USD](total-tcv-usd.md) — Total contract value
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Total Renewal Booking Amount

```sql
SELECT 
    SUM(CASE WHEN is_renewal = 1 THEN booking_amount_usd ELSE 0 END) AS renewal_booking_amount_usd
FROM bookings
```

### Renewal Booking Amount by Customer Segment

```sql
SELECT 
    customers.segment,
    SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END) AS renewal_booking_amount_usd
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
ORDER BY renewal_booking_amount_usd DESC
```

### Renewal vs. Net New Revenue Mix

```sql
SELECT 
    dates.fiscal_year,
    SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END) AS renewal_booking_amount_usd,
    SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END) AS net_new_booking_amount_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year
ORDER BY dates.fiscal_year
```

---

## Related Concepts

- [Renewal](../glossary/renewal.md) — Contract renewal transaction
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Customer Retention — Ability to retain existing customers
- Renewal Revenue — Revenue from contract renewals

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Renewal Glossary](../glossary/renewal.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: renewal_booking_amount_usd
- **Measure Type**: Revenue
- **Aggregation**: SUM
- **Condition**: is_renewal = 1
- **Base Entity**: bookings
- **Base Field**: booking_amount_usd
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
