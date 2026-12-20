---
title: Total Booking Amount USD
type: measure
description: Total booked sales amount in US dollars after pricing and discount adjustments
resource: measures
tags: [okf, measure, revenue, booking, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total Booking Amount USD

## Business Definition

Total Booking Amount USD measures the total booked sales amount in US dollars after pricing and discount adjustments. It represents the primary revenue metric for completed booking transactions.

---

## Formula

```sql
SUM(bookings.booking_amount_usd)
```

---

## Aggregation

**Type**: Sum  
**Aggregation Method**: Sum of booking amounts  
**Currency**: USD  
**Additive**: Yes - Can be summed across all dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: booking_amount_usd

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Core sales revenue measurement
- [Revenue Management](../domains/revenue-management.md) - Primary revenue metric

---

## Business Rules

1. Sums the booking_amount_usd field from all booking transactions
2. Represents revenue after discounts have been applied
3. All amounts are in US dollars
4. Can be aggregated across all dimensions
5. Includes both renewal and net new business

---

## Analytical Use Cases

1. **Revenue Analysis** - Track total revenue over time
2. **Performance Measurement** - Measure revenue by any dimension
3. **Trend Analysis** - Identify revenue trends and patterns
4. **Target Tracking** - Compare actual revenue to targets

---

## Related Measures

- [Renewal Booking Amount USD](./renewal-booking-amount-usd.md) - Renewal portion of booking amount
- [Net New Booking Amount USD](./net-new-booking-amount-usd.md) - New business portion of booking amount
- [Total ACV USD](./total-acv-usd.md) - Annualized contract value
- [Total TCV USD](./total-tcv-usd.md) - Total contract value
- [Average Booking Value USD](./average-booking-value-usd.md) - Uses booking amount in calculation

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
