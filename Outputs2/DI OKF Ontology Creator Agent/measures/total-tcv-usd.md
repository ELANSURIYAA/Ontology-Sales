---
title: Total TCV USD
type: measure
description: Total contract value in US dollars over full contract term
resource: measures
tags: [okf, measure, revenue, tcv, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total TCV USD

## Business Definition

Total TCV USD measures the total contract value in US dollars over the full contract term across all booking transactions. TCV represents the complete value commitment over the entire contract duration, providing visibility into long-term revenue commitments.

This measure is essential for tracking total contract commitments, multi-year deal values, and long-term revenue pipeline.

---

## Formula

```sql
SUM(bookings.tcv_usd)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Base Field**: bookings.tcv_usd

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Total TCV by customer, segment, industry
- [Products](../entities/products.md) — Total TCV by product, family, technology domain
- [Partners](../entities/partners.md) — Total TCV by partner, type, tier
- [Geographies](../entities/geographies.md) — Total TCV by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Total TCV by sales rep, team, role
- [Contracts](../entities/contracts.md) — Total TCV by contract type, term
- [Dates](../entities/dates.md) — Total TCV by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Contract Commitment Tracking

Track total contract commitments:
- Monitor total TCV trends over time
- Track multi-year contract values
- Compare TCV against targets and forecasts

### Long-Term Revenue Pipeline

Analyze long-term revenue commitments:
- Track future revenue commitments from multi-year contracts
- Evaluate contract term preferences
- Monitor contract renewal pipeline

### Deal Size Analysis

Analyze total deal values:
- Compare TCV across customer segments
- Identify large multi-year deals
- Evaluate deal size trends

### Customer Lifetime Value

Support customer lifetime value analysis:
- Track total contract value per customer
- Analyze customer commitment levels
- Evaluate customer relationship depth

---

## Related Measures

- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total ACV USD](total-acv-usd.md) — Total annual contract value
- [Renewal Booking Amount USD](renewal-booking-amount-usd.md) — Renewal revenue
- [Net New Booking Amount USD](net-new-booking-amount-usd.md) — Net new revenue
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Total TCV

```sql
SELECT SUM(tcv_usd) AS total_tcv_usd
FROM bookings
```

### TCV by Customer Segment

```sql
SELECT 
    customers.segment,
    SUM(bookings.tcv_usd) AS total_tcv_usd
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
ORDER BY total_tcv_usd DESC
```

### TCV by Contract Term

```sql
SELECT 
    contracts.term_months,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.tcv_usd) AS total_tcv_usd
FROM bookings
JOIN contracts ON bookings.contract_key = contracts.contract_key
GROUP BY contracts.term_months
ORDER BY contracts.term_months
```

---

## Related Concepts

- [TCV](../glossary/tcv.md) — Total Contract Value
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Contract Commitment — Total value commitment over contract term
- Multi-Year Deal — Contract spanning multiple years

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [TCV Glossary](../glossary/tcv.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: total_tcv_usd
- **Measure Type**: Revenue
- **Aggregation**: SUM
- **Base Entity**: bookings
- **Base Field**: tcv_usd
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
