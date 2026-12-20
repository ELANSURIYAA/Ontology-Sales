---
title: Geography Management Domain
type: domain
description: Geographic territory management and regional sales analysis
resource: domains
tags: [okf, domain, geography, region, territory]
timestamp: 2026-07-28T00:00:00Z
---

# Geography Management Domain

## Business Description

The Geography Management domain encompasses geographic territory management and regional sales analysis capabilities. It provides geographic sales territory attributes used to analyze bookings by region, theater, and country, enabling location-based performance measurement and territory management.

---

## Business Purpose

This domain enables organizations to:

- Analyze sales performance by geographic region
- Track territory-level booking and revenue metrics
- Support geographic sales planning and quota allocation
- Compare performance across regions, theaters, and countries
- Enable location-based market analysis
- Support geographic expansion and market penetration strategies

---

## Related Entities

### Primary Entity
- [Geography](../entities/geography.md) - Geographic sales territory attributes for regional analysis

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Geographic location of sales transactions
- [Customer](../entities/customer.md) - Customer headquarters location context

---

## Related Measures

Geography-related analysis uses measures from the Sales Analytics and Revenue Management domains:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by geography
- [Booking Count](../measures/booking-count.md) - Transaction volume by geography
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by geography
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by geography
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by geography

---

## Related Relationships

- [Bookings to Geographies](../relationships/bookings-to-geographies.md) - Links booking transactions to geography dimension

---

## Key Business Concepts

- [Theater](../glossary/theater.md) - Intermediate sales territory grouping within a region

---

## Geographic Hierarchy

### Three-Level Territory Structure

```
Region (High-Level)
└── Theater (Intermediate)
    └── Country (Detailed)
```

### Geographic Levels

1. **Region** - High-level geographic region for sales reporting (Americas, EMEA, APJC)
2. **Theater** - Intermediate sales territory grouping within a region
3. **Country** - Country-level geographic detail

---

## Standard Regions

- **Americas** - North America, Latin America, and Caribbean
- **EMEA** - Europe, Middle East, and Africa
- **APJC** - Asia Pacific and Japan

---

## Analytical Use Cases

1. **Regional Performance Analysis** - Compare sales performance across major regions
2. **Theater Analysis** - Evaluate intermediate territory performance
3. **Country Analysis** - Analyze country-level sales and market penetration
4. **Geographic Trends** - Track geographic performance trends over time
5. **Market Penetration Analysis** - Assess market coverage and opportunity by geography
6. **Territory Planning** - Support quota allocation and territory design
7. **Geographic Mix Analysis** - Analyze revenue composition by geography

---

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_geography  
**Primary Key**: geography_key  
**Type**: Slowly Changing Dimension

---

## Business Rules

1. Each geography record must have a unique geography_key (surrogate key)
2. Region is required for all geography records
3. Theater provides intermediate grouping within regions
4. Country provides detailed geographic classification
5. Geographic hierarchy supports drill-down analysis from region to theater to country
6. Geography dimension represents sales territory, not customer location

---

## Geographic Territory vs Customer Location

**Important Distinction**:
- **Geography Dimension** - Represents the sales territory where the booking is recorded
- **Customer HQ Location** - Represents the customer's headquarters location (stored in Customer dimension)

These may differ when customers purchase through territories different from their headquarters location.

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Geography dimension for booking analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Revenue by geographic territory
- [Customer Management](./customer-management.md) - Customer headquarters location
- [Sales Operations](./sales-operations.md) - Sales rep territory coverage
- [Partner Management](./partner-management.md) - Partner geographic coverage
- [Product Management](./product-management.md) - Product performance by geography

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Geography Entity →](../entities/geography.md)
- [View Related Relationships →](../relationships/index.md)
