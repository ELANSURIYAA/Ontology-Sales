---
title: Total ACV USD
type: measure
description: Total annual contract value in US dollars
resource: measures
tags: [okf, measure, revenue, acv, contract, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total ACV USD

## Business Definition

Total ACV USD measures the total annual contract value in US dollars. It represents the annualized revenue from booking transactions, providing a normalized view of contract value regardless of contract term length.

---

## Formula

```sql
SUM(bookings.acv_usd)
```

---

## Aggregation

**Type**: Sum  
**Aggregation Method**: Sum of ACV values  
**Currency**: USD  
**Additive**: Yes - Can be summed across most dimensions (semi-additive across time)

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: acv_usd

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Contract value management
- [Sales Analytics](../domains/sales-analytics.md) - Annualized revenue measurement

---

## Related Concepts

- [ACV](../glossary/acv.md) - Annual Contract Value definition

---

## Business Rules

1. Sums the acv_usd field from all booking transactions
2. Represents annualized contract value regardless of term length
3. All amounts are in US dollars
4. Semi-additive across time (should not be summed across multiple time periods for the same contract)
5. Can be aggregated across non-time dimensions

---

## Analytical Use Cases

1. **Contract Value Analysis** - Track annualized contract value trends
2. **Normalized Revenue Comparison** - Compare contracts with different term lengths
3. **Recurring Revenue Analysis** - Measure annual recurring revenue potential
4. **Contract Performance** - Evaluate contract value by dimension

---

## Related Measures

- [Total TCV USD](./total-tcv-usd.md) - Total contract value over full term
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Booking amount at transaction time
- [Renewal Booking Amount USD](./renewal-booking-amount-usd.md) - Renewal revenue
- [Net New Booking Amount USD](./net-new-booking-amount-usd.md) - New business revenue

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
- [View Related Concept →](../glossary/acv.md)
