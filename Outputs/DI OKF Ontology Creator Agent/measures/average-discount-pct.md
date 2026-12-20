---
title: Average Discount Pct
type: measure
description: Average discount applied to booked items or services as a fractional percentage
resource: measures
tags: [okf, measure, pricing, discount, percentage]
timestamp: 2026-07-28T00:00:00Z
---

# Average Discount Pct

## Business Definition

Average Discount Pct measures the average discount applied to booked items or services, stored as a fractional percentage of list price. It provides insight into pricing and discounting patterns across transactions.

---

## Formula

```sql
AVG(bookings.discount_pct)
```

---

## Aggregation

**Type**: Average  
**Aggregation Method**: Average of discount percentages  
**Format**: Fractional percentage (0.10 = 10%)  
**Additive**: No - Cannot be summed across dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: discount_pct

---

## Related Domains

- [Product Management](../domains/product-management.md) - Product pricing analysis
- [Sales Analytics](../domains/sales-analytics.md) - Discount pattern analysis

---

## Business Rules

1. Calculates the average of discount_pct field from booking transactions
2. Discount percentage is stored as a fractional value (0.10 = 10% discount)
3. Cannot be summed across dimensions (non-additive)
4. Represents average discount rate, not total discount amount

---

## Analytical Use Cases

1. **Discount Analysis** - Track average discount rates over time
2. **Pricing Strategy** - Evaluate discounting patterns by dimension
3. **Product Pricing** - Analyze discount rates by product
4. **Customer Pricing** - Compare discount rates across customer segments
5. **Sales Rep Analysis** - Evaluate discounting behavior by sales rep

---

## Related Measures

- [Average Selling Price USD](./average-selling-price-usd.md) - Average price after discounts
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Revenue after discounts

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
