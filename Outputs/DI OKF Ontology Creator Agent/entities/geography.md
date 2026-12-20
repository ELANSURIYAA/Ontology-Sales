---
title: Geography
type: entity
description: Geographic sales territories with region, theater, and country attributes
resource: entities
tags: [okf, entity, dimension, geography, region, territory]
timestamp: 2026-07-28T00:00:00Z
---

# Geography

## Business Definition

The Geography entity stores geographic sales territory attributes used to analyze bookings by region, theater, and country. It enables location-based performance measurement and territory management across a three-level geographic hierarchy.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_geography  
**Entity Type**: Dimension  
**Primary Key**: geography_key  
**Type**: Slowly Changing Dimension

---

## Attributes

### Geographic Hierarchy Attributes
- **geography_key** - Surrogate key that uniquely identifies a geography record in the geography dimension
- **region** - High-level geographic region used for sales reporting, such as Americas, EMEA, or APJC
- **theater** - Intermediate sales territory grouping within a region
- **country** - Country associated with the geography record

---

## Primary Keys

- **geography_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Geographies](../relationships/bookings-to-geographies.md) - Booking transactions in this geography

---

## Measures

Geography analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by geography
- [Booking Count](../measures/booking-count.md) - Transaction volume by geography
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by geography
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by geography
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by geography

---

## Related Concepts

- [Theater](../glossary/theater.md) - Intermediate sales territory grouping within a region

---

## Business Rules

1. Each geography record must have a unique geography_key (surrogate key)
2. Region is required for all geography records
3. Theater provides intermediate grouping within regions
4. Country provides detailed geographic classification
5. Geographic hierarchy supports drill-down analysis from region to theater to country
6. Geography dimension represents sales territory, not customer location
7. Geography records may change over time (slowly changing dimension)

---

## Geographic Hierarchy

```
Region (High-Level)
└── Theater (Intermediate)
    └── Country (Detailed)
```

---

## Standard Regions

- **Americas** - North America, Latin America, and Caribbean
- **EMEA** - Europe, Middle East, and Africa
- **APJC** - Asia Pacific and Japan

---

## Data Quality Rules

- geography_key must be unique and not null
- region must not be null
- region must be a valid region value (Americas, EMEA, APJC)
- theater should be populated for territory analysis
- country should be populated for detailed geographic analysis

---

## Geographic Territory vs Customer Location

**Important Distinction**:
- **Geography Dimension** - Represents the sales territory where the booking is recorded
- **Customer HQ Location** - Represents the customer's headquarters location (stored in Customer dimension)

These may differ when customers purchase through territories different from their headquarters location.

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

## Related Domains

- [Geography Management](../domains/geography-management.md) - Primary domain for geographic analytics
- [Sales Analytics](../domains/sales-analytics.md) - Geography dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by geographic territory

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Geography Management Domain →](../domains/geography-management.md)
- [View Related Relationships →](../relationships/bookings-to-geographies.md)
