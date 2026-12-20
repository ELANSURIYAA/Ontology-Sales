---
title: Average Selling Price USD
type: measure
description: Average booked revenue per unit sold in US dollars
resource: measures
tags: [okf, measure, pricing, average, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Average Selling Price USD

## Business Definition

Average Selling Price USD measures the average booked revenue per unit sold in US dollars. It represents the effective price per unit after discounts and pricing adjustments have been applied.

---

## Formula

```sql
SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)
```

---

## Aggregation

**Type**: Calculated Average  
**Aggregation Method**: Total revenue divided by total quantity  
**Currency**: USD  
**Additive**: No - Cannot be summed across dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Fields**: booking_amount_usd, quantity

---

## Related Domains

- [Product Management](../domains/product-management.md) - Product pricing analysis
- [Sales Analytics](../domains/sales-analytics.md) - Price realization analysis

---

## Business Rules

1. Calculates total booking amount divided by total quantity
2. Uses NULLIF to prevent division by zero
3. Represents effective selling price after discounts
4. Cannot be summed across dimensions (non-additive)
5. All amounts are in US dollars

---

## Analytical Use Cases

1. **Price Realization Analysis** - Track effective selling prices over time
2. **Product Pricing** - Compare average selling prices by product
3. **Discount Impact** - Assess impact of discounting on realized prices
4. **Customer Pricing** - Analyze price variations across customer segments
5. **Competitive Pricing** - Compare pricing across markets and regions

---

## Related Measures

- [Total Booking Amount USD](./total-booking-amount-usd.md) - Numerator in calculation
- [Total Quantity](./total-quantity.md) - Denominator in calculation
- [Average Discount Pct](./average-discount-pct.md) - Discount rate affecting selling price

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
