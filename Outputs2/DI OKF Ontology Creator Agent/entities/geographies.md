---
title: Geographies
type: entity
description: Dimension entity storing geographic sales territory attributes
resource: entities
tags: [okf, entity, dimension, geographies, territories]
timestamp: 2026-07-28T00:00:00Z
---

# Geographies

## Business Definition

The Geographies entity stores geographic sales territory attributes used to analyze bookings by region, theater, and country. This dimension enables analysis of booking transactions by geographic location, sales territories, and regional performance.

Each geography record represents a unique geographic sales territory with associated hierarchical attributes used for regional analysis, territory management, and geographic performance tracking.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_geography

**Source Columns**:
- geography_key
- region
- theater
- country

---

## Attributes

### Surrogate Key

- **geography_key** — Surrogate key that uniquely identifies a geography record in the geography dimension

### Geographic Hierarchy Attributes

- **region** — High-level geographic region used for sales reporting, such as Americas, EMEA, or APJC
- **theater** — Intermediate sales territory grouping within a region
- **country** — Country associated with the geography record

---

## Primary Keys

- **geography_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Geographies](../relationships/bookings-to-geographies.md) — Many bookings can be associated with one geography

---

## Measures

All booking-related measures can be analyzed by geographic attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by geography
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by geography
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by geography
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by geography
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value by geography

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with geographies
- Sales Territory — Geographic area assigned to sales teams
- Regional Performance — Performance metrics by geographic region
- Theater — Intermediate geographic grouping

---

## Business Rules

1. **Unique Geography Key**: Each geography record must have a unique geography_key
2. **Region Values**: region should contain valid high-level geographic regions (e.g., Americas, EMEA, APJC)
3. **Theater Values**: theater should represent valid intermediate territory groupings within regions
4. **Country Values**: country should contain valid country names or codes
5. **Geographic Hierarchy**: The hierarchy should follow region → theater → country
6. **Hierarchy Consistency**: theater should be consistent with its parent region, and country should be consistent with its parent theater

---

## Usage Guidelines

### Regional Performance Analysis

Analyze booking performance by region:
- Compare booking amounts across Americas, EMEA, and APJC
- Track regional booking trends over time
- Evaluate regional growth rates

### Theater Analysis

Evaluate theater-level performance:
- Compare booking amounts across theaters within regions
- Track theater booking trends
- Identify high-performing and underperforming theaters

### Country Analysis

Assess country-level performance:
- Identify top-performing countries by booking amount
- Track country-specific booking trends
- Analyze country market penetration

### Geographic Hierarchy Analysis

Leverage the geographic hierarchy:
- Drill down from region to theater to country
- Roll up country performance to theater and region levels
- Compare performance across hierarchy levels

### Territory Management

Support sales territory planning:
- Analyze territory coverage and performance
- Identify territory expansion opportunities
- Evaluate territory assignment effectiveness

---

## Analytical Use Cases

1. **Regional Performance** — Compare booking performance across major geographic regions
2. **Theater Effectiveness** — Evaluate theater-level sales effectiveness
3. **Country Market Analysis** — Identify top-performing and emerging country markets
4. **Geographic Expansion** — Identify geographic expansion opportunities
5. **Territory Optimization** — Optimize sales territory assignments
6. **Regional Trends** — Track regional booking trends and seasonality
7. **Market Penetration** — Assess market penetration by country
8. **Geographic Product Mix** — Analyze product preferences by geography
9. **Regional Customer Segmentation** — Evaluate customer segment performance by region
10. **International vs. Domestic** — Compare international vs. domestic performance

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Geographies Relationship](../relationships/bookings-to-geographies.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: geographies
- **Entity Type**: Dimension
- **Primary Key**: geography_key
- **Attribute Count**: 4
- **Hierarchy Levels**: 3 (region → theater → country)
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_geography
- **Related Fact**: bookings
