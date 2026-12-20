---
title: Distinct Order Count
type: measure
description: Count of distinct sales orders associated with booking transactions
resource: measures
tags: [okf, measure, volume, count, orders]
timestamp: 2026-07-28T00:00:00Z
---

# Distinct Order Count

## Business Definition

Distinct Order Count measures the total number of unique sales orders associated with booking transactions. This metric provides a count of distinct orders, independent of the number of line items or booking records within each order.

This measure is essential for tracking order volume, order-level conversion rates, and understanding the relationship between orders and booking line items.

---

## Formula

```sql
COUNT(DISTINCT bookings.order_number)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: COUNT DISTINCT

**Base Field**: bookings.order_number

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Distinct order count by customer, segment, industry
- [Products](../entities/products.md) — Distinct order count by product, family, technology domain
- [Partners](../entities/partners.md) — Distinct order count by partner, type, tier
- [Geographies](../entities/geographies.md) — Distinct order count by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Distinct order count by sales rep, team, role
- [Contracts](../entities/contracts.md) — Distinct order count by contract type, term
- [Dates](../entities/dates.md) — Distinct order count by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Order Volume Tracking

Track overall order volume:
- Monitor daily, weekly, or monthly order volumes
- Identify trends in order activity
- Compare order volumes across time periods

### Order Complexity Analysis

Analyze order complexity:
- Calculate average line items per order (Booking Count / Distinct Order Count)
- Identify multi-line orders
- Analyze order composition patterns

### Customer Order Behavior

Understand customer ordering patterns:
- Track orders per customer
- Analyze order frequency by customer segment
- Identify high-frequency vs. low-frequency customers

### Sales Productivity

Measure sales productivity at order level:
- Calculate average orders per sales representative
- Track order closure rates
- Measure order processing efficiency

---

## Related Measures

- [Booking Count](booking-count.md) — Count of booking transaction records
- [Total Booking Amount USD](total-booking-amount-usd.md) — Total revenue from bookings
- [Average Booking Value USD](average-booking-value-usd.md) — Average value per booking

---

## Calculation Examples

### Total Distinct Order Count

```sql
SELECT COUNT(DISTINCT order_number) AS distinct_order_count
FROM bookings
```

### Distinct Order Count by Customer

```sql
SELECT 
    customers.customer_name,
    COUNT(DISTINCT bookings.order_number) AS distinct_order_count
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.customer_name
ORDER BY distinct_order_count DESC
```

### Average Line Items per Order

```sql
SELECT 
    COUNT(bookings.booking_id) AS total_bookings,
    COUNT(DISTINCT bookings.order_number) AS distinct_orders,
    COUNT(bookings.booking_id) / NULLIF(COUNT(DISTINCT bookings.order_number), 0) AS avg_lines_per_order
FROM bookings
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Order Number — Sales order identifier
- Order Line — Individual line item within an order
- Order Volume — Total number of orders

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: distinct_order_count
- **Measure Type**: Volume
- **Aggregation**: COUNT DISTINCT
- **Base Entity**: bookings
- **Base Field**: order_number
- **SQL Dialect**: ANSI_SQL
