---
title: Bookings to Products
type: relationship
description: Links booking transactions to product dimension for product-based analysis
resource: relationships
tags: [okf, relationship, bookings, product]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Products

## Relationship Overview

This relationship links booking transactions to the product dimension, enabling analysis of bookings by product family, technology domain, offer type, and business entity.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: product_key

---

## Target Entity

**Entity**: [Product](../entities/product.md)  
**Dataset**: products  
**Source Table**: quotetobooking.dim_product  
**Join Column**: product_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Product

---

## Business Description

Each booking transaction is associated with a specific product or service offering that was sold. Multiple booking transactions can be associated with the same product. This relationship enables product portfolio analysis and product performance measurement.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.product_key = products.product_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid product record

---

## Analytical Use Cases

1. **Product Portfolio Analysis** - Analyze product mix and portfolio composition
2. **Product Family Performance** - Compare performance across product families
3. **Technology Domain Analysis** - Evaluate technology domain revenue and adoption
4. **Offer Type Analysis** - Compare hardware vs software vs SaaS performance
5. **Product Pricing Analysis** - Analyze selling prices and discount patterns by product
6. **Product Revenue Analysis** - Track revenue contribution by product
7. **Product Quantity Analysis** - Monitor unit sales and license volumes
8. **Business Entity Performance** - Assess performance by business portfolio

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by product
- [Total Quantity](../measures/total-quantity.md) - Units sold by product
- [Booking Count](../measures/booking-count.md) - Transaction volume by product
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by product
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by product
- [Average Selling Price USD](../measures/average-selling-price-usd.md) - Average revenue per unit by product
- [Average Discount Pct](../measures/average-discount-pct.md) - Average discount by product

---

## Related Domains

- [Product Management](../domains/product-management.md) - Primary domain for product analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by product

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Product →](../entities/product.md)
