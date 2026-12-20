---
title: Net New Booking Amount USD
type: measure
description: Total booked sales amount in US dollars for non-renewal transactions
resource: measures
tags: [okf, measure, revenue, net-new, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Net New Booking Amount USD

## Business Definition

Net New Booking Amount USD measures the total booked sales amount in US dollars for non-renewal transactions. It represents revenue from new customer acquisitions and new business from existing customers, providing insight into business growth.

---

## Formula

```sql
SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)
```

---

## Aggregation

**Type**: Conditional Sum  
**Aggregation Method**: Sum of booking amounts where is_renewal = 0  
**Currency**: USD  
**Additive**: Yes - Can be summed across all dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Fields**: booking_amount_usd, is_renewal

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - New business revenue tracking
- [Sales Analytics](../domains/sales-analytics.md) - Revenue composition analysis

---

## Related Concepts

- [Net New Business](../glossary/net-new-business.md) - Non-renewal sales definition

---

## Business Rules

1. Sums booking_amount_usd only where is_renewal = 0
2. Represents revenue from new business (not renewals)
3. All amounts are in US dollars
4. Can be aggregated across all dimensions
5. Complements Renewal Booking Amount USD

---

## Analytical Use Cases

1. **New Business Analysis** - Track new business revenue trends over time
2. **Growth Measurement** - Measure revenue from new customer acquisition
3. **Revenue Mix Analysis** - Compare new business vs renewal revenue
4. **Sales Performance** - Evaluate new business generation by dimension
5. **Market Expansion** - Track new business in new markets or segments

---

## Related Measures

- [Renewal Booking Amount USD](./renewal-booking-amount-usd.md) - Renewal revenue counterpart
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Total revenue including new business
- [Total ACV USD](./total-acv-usd.md) - Annual contract value including new business

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
- [View Related Concept →](../glossary/net-new-business.md)
