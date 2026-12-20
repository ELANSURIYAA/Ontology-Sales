---
title: Product
type: entity
description: Products and service offerings sold with classification and portfolio attributes
resource: entities
tags: [okf, entity, dimension, product, portfolio]
timestamp: 2026-07-28T00:00:00Z
---

# Product

## Business Definition

The Product entity stores descriptive information about products and offers sold to customers, including product identity, family, technology domain, offer type, and business entity. It enables product portfolio management and product-based performance analysis.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_product  
**Entity Type**: Dimension  
**Primary Key**: product_key  
**Business Key**: product_id  
**Type**: Slowly Changing Dimension

---

## Attributes

### Identity Attributes
- **product_key** - Surrogate key that uniquely identifies a product record in the product dimension
- **product_id** - Business identifier or SKU assigned to the product or offer
- **product_name** - Descriptive name of the product or service offering

### Classification Attributes
- **product_family** - Higher-level grouping of related products within the portfolio
- **technology_domain** - Technology area or solution domain the product belongs to
- **offer_type** - Commercial offer classification, such as hardware, software subscription, or SaaS subscription
- **business_entity** - Internal business portfolio or organizational unit associated with the product

---

## Primary Keys

- **product_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Products](../relationships/bookings-to-products.md) - Booking transactions for this product

---

## Measures

Product analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by product
- [Total Quantity](../measures/total-quantity.md) - Units sold by product
- [Booking Count](../measures/booking-count.md) - Transaction volume by product
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by product
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by product
- [Average Selling Price USD](../measures/average-selling-price-usd.md) - Average revenue per unit by product
- [Average Discount Pct](../measures/average-discount-pct.md) - Average discount by product

---

## Related Concepts

None specific - Product is a core business entity

---

## Business Rules

1. Each product must have a unique product_key (surrogate key)
2. Each product must have a unique product_id (business key / SKU)
3. Product name is required for all product records
4. Product family provides hierarchical grouping
5. Technology domain classifies products by solution area
6. Offer type distinguishes hardware, software, and SaaS offerings
7. Business entity associates products with internal portfolios
8. Product records may change over time (slowly changing dimension)

---

## Product Hierarchy

```
Business Entity (Portfolio)
└── Technology Domain (Solution Area)
    └── Product Family (Product Group)
        └── Product (SKU)
```

---

## Offer Types

Common offer type classifications:
- **Hardware** - Physical equipment and devices
- **Software Subscription** - Licensed software with subscription terms
- **SaaS Subscription** - Cloud-based software as a service
- **Professional Services** - Consulting and implementation services
- **Support Services** - Maintenance and support offerings

---

## Data Quality Rules

- product_key must be unique and not null
- product_id must be unique and not null
- product_name must not be null
- product_family should be populated for portfolio analysis
- technology_domain should be populated for solution analysis
- offer_type must be a valid offer classification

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

## Related Domains

- [Product Management](../domains/product-management.md) - Primary domain for product analytics
- [Sales Analytics](../domains/sales-analytics.md) - Product dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by product attributes

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Product Management Domain →](../domains/product-management.md)
- [View Related Relationships →](../relationships/bookings-to-products.md)
