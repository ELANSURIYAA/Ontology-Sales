---
title: Bookings to Sales Representatives
type: relationship
description: Many-to-one relationship connecting booking transactions to sales representative dimension
resource: relationships
tags: [okf, relationship, bookings, sales-representatives]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Sales Representatives

## Business Description

This relationship connects booking transactions to the sales representatives responsible for managing customer relationships and closing deals. Each booking transaction is associated with one sales representative, which provides context about the sales person's role, team, and segment coverage.

This relationship enables analysis of booking performance by sales representative characteristics, team structure, and segment assignments.

---

## Relationship Details

**Relationship Name**: bookings_to_sales_representatives

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Sales Representatives](../entities/sales-representatives.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one sales representative

---

## Technical Mapping

**Join Condition**:
```
bookings.sales_rep_key = sales_representatives.sales_rep_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_sales_rep

**Join Keys**:
- **Left (Bookings)**: sales_rep_key
- **Right (Sales Representatives)**: sales_rep_key

---

## Business Use Cases

### Sales Representative Performance Analysis

Analyze booking performance by sales representative:
- Identify top-performing sales representatives by booking amount
- Track individual sales representative booking trends over time
- Compare sales representative performance against quotas

### Sales Role Analysis

Evaluate performance by sales role:
- Compare booking amounts across different sales roles
- Track role-specific booking trends
- Analyze role effectiveness by customer segment

### Sales Team Analysis

Assess team-level performance:
- Compare booking amounts across sales teams
- Track team booking trends
- Evaluate team composition and effectiveness

### Segment Coverage Analysis

Analyze segment coverage effectiveness:
- Compare booking amounts by segment covered
- Track segment-specific sales representative performance
- Evaluate segment assignment effectiveness

---

## Analytical Queries

### Top Sales Representatives by Booking Amount

```sql
SELECT 
    sales_representatives.rep_name,
    sales_representatives.sales_team,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN sales_representatives ON bookings.sales_rep_key = sales_representatives.sales_rep_key
GROUP BY sales_representatives.rep_name, sales_representatives.sales_team
ORDER BY total_booking_amount DESC
LIMIT 10
```

### Booking Amount by Sales Team

```sql
SELECT 
    sales_representatives.sales_team,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN sales_representatives ON bookings.sales_rep_key = sales_representatives.sales_rep_key
GROUP BY sales_representatives.sales_team
ORDER BY total_booking_amount DESC
```

### Sales Role Performance

```sql
SELECT 
    sales_representatives.sales_role,
    COUNT(DISTINCT sales_representatives.sales_rep_key) AS rep_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN sales_representatives ON bookings.sales_rep_key = sales_representatives.sales_rep_key
GROUP BY sales_representatives.sales_role
ORDER BY total_booking_amount DESC
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Sales Quota — Revenue target assigned to sales representative
- Sales Territory — Geographic or account territory assigned to sales representative
- Sales Performance — Effectiveness metrics for sales representatives

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Booking Count](../measures/booking-count.md)
- [Distinct Order Count](../measures/distinct-order-count.md)
- [Average Booking Value USD](../measures/average-booking-value-usd.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Sales Representatives Entity](../entities/sales-representatives.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_sales_representatives
- **Source Entity**: bookings
- **Target Entity**: sales_representatives
- **Relationship Type**: many_to_one
- **Join Key**: sales_rep_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_sales_rep
