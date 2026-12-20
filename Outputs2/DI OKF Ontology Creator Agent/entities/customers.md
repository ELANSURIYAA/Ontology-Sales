---
title: Customers
type: entity
description: Dimension entity storing descriptive information about customers that place orders
resource: entities
tags: [okf, entity, dimension, customers]
timestamp: 2026-07-28T00:00:00Z
---

# Customers

## Business Definition

The Customers entity stores descriptive information about customers that place orders, including identity, segment, industry, account tier, and headquarters location. This dimension enables analysis of booking transactions by customer characteristics, market segments, and geographic location.

Each customer record represents a unique customer organization with associated business attributes used for segmentation, targeting, and performance analysis.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_customer

**Source Columns**:
- customer_key
- customer_id
- customer_name
- segment
- industry
- account_tier
- hq_country
- hq_region

---

## Attributes

### Surrogate Key

- **customer_key** — Surrogate key that uniquely identifies a customer record in the customer dimension

### Business Identifiers

- **customer_id** — Business identifier assigned to the customer account
- **customer_name** — Official name of the customer organization

### Segmentation Attributes

- **segment** — Market segment the customer belongs to, such as Enterprise, Service Provider, or Public Sector
- **industry** — Industry classification of the customer organization
- **account_tier** — Strategic importance or service tier assigned to the customer account

### Geographic Attributes

- **hq_country** — Country where the customer organization's headquarters is located
- **hq_region** — Broad geographic region of the customer organization's headquarters

---

## Primary Keys

- **customer_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Customers](../relationships/bookings-to-customers.md) — Many bookings can be associated with one customer

---

## Measures

All booking-related measures can be analyzed by customer attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by customer
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by customer
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by customer
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by customer
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Renewal revenue by customer
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Net new revenue by customer
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value by customer

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with customers
- Customer Segment — Market segment classification
- Account Tier — Strategic account classification
- Industry Classification — Industry grouping

---

## Business Rules

1. **Unique Customer Key**: Each customer record must have a unique customer_key
2. **Business Identifier**: customer_id should be unique and non-null
3. **Customer Name**: customer_name should be non-null and represent the official organization name
4. **Segment Values**: segment should contain valid market segment classifications (e.g., Enterprise, Service Provider, Public Sector)
5. **Industry Classification**: industry should follow a standard industry classification system
6. **Account Tier**: account_tier should represent strategic importance or service level
7. **Geographic Consistency**: hq_country and hq_region should be geographically consistent

---

## Usage Guidelines

### Customer Segmentation Analysis

Analyze booking performance by customer segment:
- Compare booking amounts across Enterprise, Service Provider, and Public Sector segments
- Track customer acquisition and retention by segment
- Evaluate average booking values by segment

### Industry Analysis

Evaluate industry-specific performance:
- Identify top-performing industries by booking amount
- Track industry trends over time
- Analyze product preferences by industry

### Account Tier Analysis

Assess strategic account performance:
- Compare booking amounts by account tier
- Track renewal rates by account tier
- Evaluate sales coverage by account tier

### Geographic Analysis

Analyze customer headquarters location:
- Compare booking amounts by customer headquarters region
- Track international vs. domestic customer performance
- Identify geographic expansion opportunities

### Customer Profiling

Build comprehensive customer profiles:
- Combine segment, industry, and account tier attributes
- Identify ideal customer profiles
- Target similar customers for acquisition

---

## Analytical Use Cases

1. **Top Customer Analysis** — Identify highest-value customers by booking amount, ACV, or TCV
2. **Segment Performance** — Compare booking performance across customer segments
3. **Industry Trends** — Track booking trends by industry classification
4. **Account Tier Effectiveness** — Evaluate strategic account program effectiveness
5. **Geographic Distribution** — Analyze customer distribution by headquarters location
6. **Customer Retention** — Track renewal rates by customer attributes
7. **Customer Acquisition** — Measure net new customer bookings by segment and industry
8. **Cross-Sell Analysis** — Identify product cross-sell opportunities by customer
9. **Customer Lifetime Value** — Calculate total booking value by customer over time
10. **Churn Risk Analysis** — Identify at-risk customers based on booking patterns

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Customers Relationship](../relationships/bookings-to-customers.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: customers
- **Entity Type**: Dimension
- **Primary Key**: customer_key
- **Attribute Count**: 8
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_customer
- **Related Fact**: bookings
