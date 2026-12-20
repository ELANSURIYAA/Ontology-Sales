---
title: Renewal Booking Amount USD
type: measure
description: Total booked sales amount in US dollars for renewal transactions
resource: measures
tags: [okf, measure, revenue, renewal, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Renewal Booking Amount USD

## Business Definition

Renewal Booking Amount USD measures the total booked sales amount in US dollars for renewal transactions. It represents revenue from existing customer contract renewals, providing insight into customer retention and recurring revenue.

---

## Formula

```sql
SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)
```

---

## Aggregation

**Type**: Conditional Sum  
**Aggregation Method**: Sum of booking amounts where is_renewal = 1  
**Currency**: USD  
**Additive**: Yes - Can be summed across all dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Fields**: booking_amount_usd, is_renewal

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Renewal revenue tracking
- [Sales Analytics](../domains/sales-analytics.md) - Revenue composition analysis

---

## Related Concepts

- [Renewal](../glossary/renewal.md) - Contract renewal transaction definition

---

## Business Rules

1. Sums booking_amount_usd only where is_renewal = 1
2. Represents revenue from contract renewals
3. All amounts are in US dollars
4. Can be aggregated across all dimensions
5. Complements Net New Booking Amount USD

---

## Analytical Use Cases

1. **Renewal Revenue Analysis** - Track renewal revenue trends over time
2. **Customer Retention** - Measure revenue from existing customers
3. **Revenue Mix Analysis** - Compare renewal vs new business revenue
4. **Renewal Rate Analysis** - Calculate renewal rates and retention metrics
5. **Customer Success** - Evaluate customer retention by dimension

---

## Related Measures

- [Net New Booking Amount USD](./net-new-booking-amount-usd.md) - New business revenue counterpart
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Total revenue including renewals
- [Total ACV USD](./total-acv-usd.md) - Annual contract value including renewals

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
- [View Related Concept →](../glossary/renewal.md)
