---
title: Booking Count
type: measure
description: Count of booking transaction records
resource: measures
tags: [okf, measure, volume, count, bookings]
timestamp: 2026-07-28T00:00:00Z
---

# Booking Count

## Business Definition

Booking Count measures the total number of booking transaction records. It provides a volume metric for tracking the number of individual booking events regardless of their financial value.

---

## Formula

```sql
COUNT(bookings.booking_id)
```

---

## Aggregation

**Type**: Count  
**Aggregation Method**: Count of records  
**Additive**: Yes - Can be summed across all dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: booking_id

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Core sales volume measurement
- [Revenue Management](../domains/revenue-management.md) - Transaction volume tracking

---

## Business Rules

1. Each booking transaction is counted once
2. Counts all booking records regardless of booking amount
3. Can be aggregated across all dimensions
4. Useful for measuring transaction volume and activity levels

---

## Analytical Use Cases

1. **Transaction Volume Analysis** - Track number of booking transactions over time
2. **Activity Measurement** - Measure booking activity levels by dimension
3. **Productivity Analysis** - Assess sales rep productivity by transaction count
4. **Trend Analysis** - Identify booking volume trends and patterns

---

## Related Measures

- [Distinct Order Count](./distinct-order-count.md) - Count of distinct orders
- [Average Booking Value USD](./average-booking-value-usd.md) - Uses booking count in calculation
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Revenue counterpart to volume

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
