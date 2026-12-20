---
title: Total TCV USD
type: measure
description: Total contract value in US dollars over the full contract term
resource: measures
tags: [okf, measure, revenue, tcv, contract, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Total TCV USD

## Business Definition

Total TCV USD measures the total contract value in US dollars over the full contract term. It represents the complete revenue value of contracts regardless of their duration, providing a view of total contract commitment.

---

## Formula

```sql
SUM(bookings.tcv_usd)
```

---

## Aggregation

**Type**: Sum  
**Aggregation Method**: Sum of TCV values  
**Currency**: USD  
**Additive**: Yes - Can be summed across most dimensions (semi-additive across time)

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: tcv_usd

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Contract value management
- [Sales Analytics](../domains/sales-analytics.md) - Total contract value measurement

---

## Related Concepts

- [TCV](../glossary/tcv.md) - Total Contract Value definition

---

## Business Rules

1. Sums the tcv_usd field from all booking transactions
2. Represents total contract value over the full contract term
3. All amounts are in US dollars
4. Semi-additive across time (should not be summed across multiple time periods for the same contract)
5. Can be aggregated across non-time dimensions
6. TCV = ACV × contract term in years

---

## Analytical Use Cases

1. **Contract Value Analysis** - Track total contract value commitments
2. **Long-term Revenue Analysis** - Measure total contract commitments
3. **Contract Performance** - Evaluate total contract value by dimension
4. **Pipeline Value** - Assess total value of contract commitments

---

## Related Measures

- [Total ACV USD](./total-acv-usd.md) - Annualized contract value
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Booking amount at transaction time
- [Renewal Booking Amount USD](./renewal-booking-amount-usd.md) - Renewal revenue
- [Net New Booking Amount USD](./net-new-booking-amount-usd.md) - New business revenue

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
- [View Related Concept →](../glossary/tcv.md)
