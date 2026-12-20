---
title: Total Quantity
type: measure
description: Total number of units, licenses, or services booked
resource: measures
tags: [okf, measure, volume, quantity, units]
timestamp: 2026-07-28T00:00:00Z
---

# Total Quantity

## Business Definition

Total Quantity measures the total number of units, licenses, or services booked across all booking transactions. This metric provides a volume-based view of sales activity, independent of pricing and revenue.

This measure is essential for tracking product and service unit volumes, capacity planning, and understanding physical or license-based sales performance.

---

## Formula

```sql
SUM(bookings.quantity)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: SUM

**Base Field**: bookings.quantity

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Total quantity by customer, segment, industry
- [Products](../entities/products.md) — Total quantity by product, family, technology domain
- [Partners](../entities/partners.md) — Total quantity by partner, type, tier
- [Geographies](../entities/geographies.md) — Total quantity by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Total quantity by sales rep, team, role
- [Contracts](../entities/contracts.md) — Total quantity by contract type, term
- [Dates](../entities/dates.md) — Total quantity by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Product Volume Tracking

Track product and service unit volumes:
- Monitor total units sold by product
- Track license volumes by product family
- Analyze service subscription volumes

### Capacity Planning

Support capacity and resource planning:
- Forecast product demand based on quantity trends
- Plan inventory and supply chain requirements
- Estimate service delivery capacity needs

### Market Share Analysis

Analyze market penetration:
- Track unit market share by product
- Compare unit volumes across geographies
- Evaluate competitive positioning

### Pricing Analysis

Support pricing strategy:
- Calculate average selling price per unit (Total Booking Amount / Total Quantity)
- Analyze volume-based pricing effectiveness
- Evaluate quantity discount impacts

---

## Related Measures

- [Total Booking Amount USD](total-booking-amount-usd.md) — Total revenue from bookings
- [Average Selling Price USD](average-selling-price-usd.md) — Average revenue per unit
- [Booking Count](booking-count.md) — Count of booking transactions

---

## Calculation Examples

### Total Quantity

```sql
SELECT SUM(quantity) AS total_quantity
FROM bookings
```

### Total Quantity by Product

```sql
SELECT 
    products.product_name,
    SUM(bookings.quantity) AS total_quantity
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_name
ORDER BY total_quantity DESC
```

### Quantity Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.quantity) AS total_quantity
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Unit Volume — Total number of units sold
- License Count — Total number of licenses sold
- Service Volume — Total number of services booked

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: total_quantity
- **Measure Type**: Volume
- **Aggregation**: SUM
- **Base Entity**: bookings
- **Base Field**: quantity
- **SQL Dialect**: ANSI_SQL
