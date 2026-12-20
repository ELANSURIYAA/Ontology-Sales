---
title: Products
type: entity
description: Dimension entity storing descriptive information about products and offers sold to customers
resource: entities
tags: [okf, entity, dimension, products]
timestamp: 2026-07-28T00:00:00Z
---

# Products

## Business Definition

The Products entity stores descriptive information about products and offers sold to customers, including product identity, family, technology domain, offer type, and business entity. This dimension enables analysis of booking transactions by product characteristics, technology areas, and commercial offer types.

Each product record represents a unique product or service offering with associated business attributes used for portfolio management, product performance analysis, and strategic planning.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_product

**Source Columns**:
- product_key
- product_id
- product_name
- product_family
- technology_domain
- offer_type
- business_entity

---

## Attributes

### Surrogate Key

- **product_key** — Surrogate key that uniquely identifies a product record in the product dimension

### Business Identifiers

- **product_id** — Business identifier or SKU assigned to the product or offer
- **product_name** — Descriptive name of the product or service offering

### Product Hierarchy Attributes

- **product_family** — Higher-level grouping of related products within the portfolio
- **technology_domain** — Technology area or solution domain the product belongs to
- **business_entity** — Internal business portfolio or organizational unit associated with the product

### Commercial Attributes

- **offer_type** — Commercial offer classification, such as hardware, software subscription, or SaaS subscription

---

## Primary Keys

- **product_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Products](../relationships/bookings-to-products.md) — Many bookings can be associated with one product

---

## Measures

All booking-related measures can be analyzed by product attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by product
- [Total Quantity](../measures/total-quantity.md) — Total quantity sold by product
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by product
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by product
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by product
- [Average Selling Price USD](../measures/average-selling-price-usd.md) — Average selling price by product
- [Average Discount Pct](../measures/average-discount-pct.md) — Average discount by product

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with products
- Product Portfolio — Complete set of products and offers
- Technology Domain — Technology area or solution category
- Offer Type — Commercial offering classification

---

## Business Rules

1. **Unique Product Key**: Each product record must have a unique product_key
2. **Business Identifier**: product_id should be unique and non-null, representing the SKU or product code
3. **Product Name**: product_name should be non-null and represent the official product or offer name
4. **Product Family**: product_family should represent a valid higher-level product grouping
5. **Technology Domain**: technology_domain should classify the product into a recognized technology area
6. **Offer Type**: offer_type should contain valid commercial classifications (e.g., hardware, software subscription, SaaS subscription)
7. **Business Entity**: business_entity should map to a valid internal business unit or portfolio

---

## Usage Guidelines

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

### Business Entity Analysis

Evaluate business unit performance:
- Compare booking amounts by business entity
- Track business entity growth rates
- Assess portfolio contribution by business unit

---

## Analytical Use Cases

1. **Top Product Analysis** — Identify highest-revenue products by booking amount, ACV, or TCV
2. **Product Mix Analysis** — Analyze product portfolio composition and balance
3. **Technology Trends** — Track booking trends by technology domain
4. **Offer Type Trends** — Monitor shift from hardware to software to SaaS
5. **Product Pricing** — Analyze average selling prices and discount levels by product
6. **Product Adoption** — Track new product adoption rates
7. **Cross-Sell Analysis** — Identify product cross-sell and bundle opportunities
8. **Product Lifecycle** — Monitor product performance across lifecycle stages
9. **Portfolio Optimization** — Identify underperforming products for rationalization
10. **Competitive Analysis** — Compare product performance against market trends

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Products Relationship](../relationships/bookings-to-products.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: products
- **Entity Type**: Dimension
- **Primary Key**: product_key
- **Attribute Count**: 7
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_product
- **Related Fact**: bookings
