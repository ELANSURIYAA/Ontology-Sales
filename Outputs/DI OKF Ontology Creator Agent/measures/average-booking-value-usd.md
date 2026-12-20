---
title: Average Booking Value USD
type: measure
description: Average booking value in US dollars per distinct booking transaction
resource: measures
tags: [okf, measure, pricing, average, booking, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Average Booking Value USD

## Business Definition

Average Booking Value USD measures the average booking value in US dollars per distinct booking transaction. It represents the typical transaction size and provides insight into deal size patterns.

---

## Formula

```sql
SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)
```

---

## Aggregation

**Type**: Calculated Average  
**Aggregation Method**: Total revenue divided by distinct booking count  
**Currency**: USD  
**Additive**: No - Cannot be summed across dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Fields**: booking_amount_usd, booking_id

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Transaction size analysis
- [Revenue Management](../domains/revenue-management.md) - Deal size measurement

---

## Business Rules

1. Calculates total booking amount divided by distinct booking count
2. Uses NULLIF to prevent division by zero
3. Represents average transaction value
4. Cannot be summed across dimensions (non-additive)
5. All amounts are in US dollars

---

## Analytical Use Cases

1. **Deal Size Analysis** - Track average transaction sizes over time
2. **Sales Rep Performance** - Compare average deal sizes by sales rep
3. **Customer Analysis** - Analyze average transaction size by customer segment
4. **Product Analysis** - Evaluate average deal size by product
5. **Trend Analysis** - Identify trends in transaction sizes

---

## Related Measures

- [Total Booking Amount USD](./total-booking-amount-usd.md) - Numerator in calculation
- [Booking Count](./booking-count.md) - Denominator in calculation
- [Average Selling Price USD](./average-selling-price-usd.md) - Average price per unit

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
