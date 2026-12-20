---
title: Product Management Domain
type: domain
description: Product portfolio management, offering classification, and product analytics
resource: domains
tags: [okf, domain, product, portfolio, offering]
timestamp: 2026-07-28T00:00:00Z
---

# Product Management Domain

## Business Description

The Product Management domain encompasses product portfolio management, offering classification, and product analytics capabilities. It provides descriptive information about products and service offerings including product identity, family groupings, technology domains, offer types, and business entity associations.

---

## Business Purpose

This domain enables organizations to:

- Manage and analyze product portfolio composition
- Classify products by family, technology domain, and offer type
- Track product performance across business dimensions
- Support product strategy and portfolio decisions
- Analyze product mix and offering effectiveness
- Measure product-level revenue and booking metrics

---

## Related Entities

### Primary Entity
- [Product](../entities/product.md) - Products and service offerings sold to customers with classification attributes

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Product sales transactions and performance data

---

## Related Measures

### Volume Metrics
- [Total Quantity](../measures/total-quantity.md) - Units, licenses, or services sold by product
- [Booking Count](../measures/booking-count.md) - Transaction volume by product

### Revenue Metrics
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by product
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by product
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by product

### Pricing Metrics
- [Average Selling Price USD](../measures/average-selling-price-usd.md) - Average revenue per unit by product
- [Average Discount Pct](../measures/average-discount-pct.md) - Average discount by product

---

## Related Relationships

- [Bookings to Products](../relationships/bookings-to-products.md) - Links booking transactions to product dimension

---

## Product Classification Attributes

### Product Identity
- **Product ID** - Business identifier or SKU
- **Product Name** - Descriptive product or service name

### Product Hierarchy
- **Product Family** - Higher-level grouping of related products
- **Technology Domain** - Technology area or solution domain
- **Business Entity** - Internal business portfolio or organizational unit

### Offer Classification
- **Offer Type** - Commercial offer classification (hardware, software subscription, SaaS subscription)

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

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_product  
**Primary Key**: product_key  
**Business Key**: product_id  
**Type**: Slowly Changing Dimension

---

## Business Rules

1. Each product must have a unique product_key (surrogate key)
2. Each product must have a unique product_id (business key / SKU)
3. Product name is required for all product records
4. Product family provides hierarchical grouping
5. Technology domain classifies products by solution area
6. Offer type distinguishes hardware, software, and SaaS offerings
7. Business entity associates products with internal portfolios

---

## Product Hierarchy

```
Business Entity (Portfolio)
└── Technology Domain (Solution Area)
    └── Product Family (Product Group)
        └── Product (SKU)
            └── Offer Type (Commercial Classification)
```

---

## Offer Type Classifications

- **Hardware** - Physical equipment and devices
- **Software Subscription** - Licensed software with subscription terms
- **SaaS Subscription** - Cloud-based software as a service

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Product dimension for booking analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Revenue by product attributes
- [Customer Management](./customer-management.md) - Product adoption by customer segment
- [Contract Management](./contract-management.md) - Product contract terms
- [Partner Management](./partner-management.md) - Product distribution channels
- [Geography Management](./geography-management.md) - Product performance by region

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Product Entity →](../entities/product.md)
- [View Related Measures →](../measures/index.md)
