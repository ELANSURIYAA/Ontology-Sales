---
title: Bookings to Customers
type: relationship
description: Many-to-one relationship connecting booking transactions to customer dimension
resource: relationships
tags: [okf, relationship, bookings, customers]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Customers

## Business Description

This relationship connects booking transactions to the customers that placed the orders. Each booking transaction is associated with one customer organization, which provides context about the customer's segment, industry, account tier, and headquarters location.

This relationship enables analysis of booking performance by customer characteristics, market segments, and geographic location.

---

## Relationship Details

**Relationship Name**: bookings_to_customers

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Customers](../entities/customers.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one customer

---

## Technical Mapping

**Join Condition**:
```
bookings.customer_key = customers.customer_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_customer

**Join Keys**:
- **Left (Bookings)**: customer_key
- **Right (Customers)**: customer_key

---

## Business Use Cases

### Customer Segmentation Analysis

Analyze booking performance by customer segment:
- Compare booking amounts across Enterprise, Service Provider, and Public Sector segments
- Track customer acquisition and retention by segment
- Evaluate segment-specific product preferences

### Industry Analysis

Evaluate booking performance by industry:
- Identify top-performing industries by booking amount
- Track industry-specific booking trends
- Analyze product adoption by industry

### Account Tier Analysis

Assess strategic account performance:
- Compare booking amounts by account tier
- Track renewal rates by account tier
- Evaluate sales coverage effectiveness by tier

### Customer Lifetime Value

Calculate customer lifetime value:
- Track total booking amounts by customer over time
- Analyze customer retention and repeat purchase patterns
- Identify high-value customers for strategic focus

---

## Analytical Queries

### Top Customers by Booking Amount

```sql
SELECT 
    customers.customer_name,
    customers.segment,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.customer_name, customers.segment
ORDER BY total_booking_amount DESC
LIMIT 10
```

### Booking Amount by Customer Segment

```sql
SELECT 
    customers.segment,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.segment
```

### Industry Performance

```sql
SELECT 
    customers.industry,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN customers ON bookings.customer_key = customers.customer_key
GROUP BY customers.industry
ORDER BY total_booking_amount DESC
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Customer Segment — Market segment classification
- Account Tier — Strategic account classification
- Industry Classification — Industry grouping

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md)
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md)
- [Booking Count](../measures/booking-count.md)
- [Average Booking Value USD](../measures/average-booking-value-usd.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Customers Entity](../entities/customers.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_customers
- **Source Entity**: bookings
- **Target Entity**: customers
- **Relationship Type**: many_to_one
- **Join Key**: customer_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_customer
