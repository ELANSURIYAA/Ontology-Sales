---
title: Total Quantity
type: measure
description: Total number of units, licenses, or services booked
resource: measures
tags: [okf, measure, volume, quantity, units]
timestamp: 2026-07-28T00:00:00Z
---

# Total Quantity

## Business Definition

Total Quantity measures the total number of units, licenses, or services booked across all transactions. It provides a volume metric for tracking the quantity of items sold regardless of their individual prices.

---

## Formula

```sql
SUM(bookings.quantity)
```

---

## Aggregation

**Type**: Sum  
**Aggregation Method**: Sum of quantity values  
**Additive**: Yes - Can be summed across all dimensions

---

## Related Entities

**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: quantity

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Unit volume measurement
- [Product Management](../domains/product-management.md) - Product quantity analysis

---

## Business Rules

1. Sums the quantity field from all booking transactions
2. Represents units, licenses, or services depending on product type
3. Can be aggregated across all dimensions
4. Used in calculating average selling price

---

## Analytical Use Cases

1. **Unit Volume Analysis** - Track total units sold over time
2. **Product Quantity Analysis** - Measure quantity sold by product
3. **License Volume Tracking** - Monitor software license volumes
4. **Pricing Analysis** - Calculate average selling price per unit

---

## Related Measures

- [Booking Count](./booking-count.md) - Count of transactions
- [Total Booking Amount USD](./total-booking-amount-usd.md) - Revenue from units sold
- [Average Selling Price USD](./average-selling-price-usd.md) - Uses total quantity in calculation

---

## Navigation

- [← Back to Measures Index](./index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Related Entity →](../entities/booking-transaction.md)
