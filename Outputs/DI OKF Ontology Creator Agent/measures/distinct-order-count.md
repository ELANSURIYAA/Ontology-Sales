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

Distinct Order Count measures the total number of unique sales orders associated with booking transactions. It provides a volume metric for tracking the number of distinct orders, as multiple booking line items may be associated with a single order.

---

## Formula

```sql
COUNT(DISTINCT bookings.order_number)
```

---

## Aggregation

**Type**: Distinct Count  
**Aggregation Method**: Count of unique order numbers  
**Additive**: No - Cannot be summed across dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: order_number

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Order volume measurement
- [Revenue Management](../domains/revenue-management.md) - Order-based analysis

---

## Business Rules

1. Each unique order number is counted once
2. Multiple booking line items with the same order number count as one order
3. Cannot be summed across dimensions (non-additive)
4. Useful for measuring order-level activity vs line-level activity

---

## Analytical Use Cases

1. **Order Volume Analysis** - Track number of distinct orders over time
2. **Order vs Line Analysis** - Compare order count to booking count to understand order complexity
3. **Order Productivity** - Measure sales rep productivity at order level
4. **Order Size Analysis** - Calculate average lines per order

---

## Related Measures

- [Booking Count](./booking-count.md) - Count of booking line items
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Revenue by order
- [Average Booking Value USD](./average-booking-value-usd.md) - Average value per booking line

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
