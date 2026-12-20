---
title: Bookings to Products
type: relationship
description: Many-to-one relationship connecting booking transactions to product dimension
resource: relationships
tags: [okf, relationship, bookings, products]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Products

## Business Description

This relationship connects booking transactions to the products and offers sold to customers. Each booking transaction is associated with one product, which provides context about the product family, technology domain, offer type, and business entity.

This relationship enables analysis of booking performance by product characteristics, technology areas, and commercial offer types.

---

## Relationship Details

**Relationship Name**: bookings_to_products

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Products](../entities/products.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one product

---

## Technical Mapping

**Join Condition**:
```
bookings.product_key = products.product_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_product

**Join Keys**:
- **Left (Bookings)**: product_key
- **Right (Products)**: product_key

---

## Business Use Cases

### Product Performance Analysis

Analyze booking performance by product:
- Identify top-performing products by booking amount
- Track product booking trends over time
- Compare product performance across customer segments

### Product Family Analysis

Evaluate product family performance:
- Compare booking amounts across product families
- Track product family growth rates
- Identify strategic product families

### Technology Domain Analysis

Assess technology domain performance:
- Analyze booking amounts by technology domain
- Track technology domain trends
- Evaluate technology portfolio balance

### Offer Type Analysis

Compare commercial offer types:
- Analyze hardware vs. software vs. SaaS booking amounts
- Track subscription vs. perpetual license trends
- Evaluate offer type preferences by customer segment

---

## Analytical Queries

### Top Products by Booking Amount

```sql
SELECT 
    products.product_name,
    products.product_family,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_name, products.product_family
ORDER BY total_booking_amount DESC
LIMIT 10
```

### Booking Amount by Product Family

```sql
SELECT 
    products.product_family,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_family
ORDER BY total_booking_amount DESC
```

### Technology Domain Performance

```sql
SELECT 
    products.technology_domain,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    SUM(bookings.quantity) AS total_quantity
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.technology_domain
ORDER BY total_booking_amount DESC
```

### Offer Type Mix

```sql
SELECT 
    products.offer_type,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.offer_type
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Product Portfolio — Complete set of products and offers
- Technology Domain — Technology area or solution category
- Offer Type — Commercial offering classification

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total Quantity](../measures/total-quantity.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Booking Count](../measures/booking-count.md)
- [Average Selling Price USD](../measures/average-selling-price-usd.md)
- [Average Discount Pct](../measures/average-discount-pct.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Products Entity](../entities/products.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_products
- **Source Entity**: bookings
- **Target Entity**: products
- **Relationship Type**: many_to_one
- **Join Key**: product_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_product
