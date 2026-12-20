---
title: Bookings to Geographies
type: relationship
description: Links booking transactions to geography dimension for location-based analysis
resource: relationships
tags: [okf, relationship, bookings, geography, region]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Geographies

## Relationship Overview

This relationship links booking transactions to the geography dimension, enabling location-based analysis of bookings by region, theater, and country.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: geography_key

---

## Target Entity

**Entity**: [Geography](../entities/geography.md)  
**Dataset**: geographies  
**Source Table**: quotetobooking.dim_geography  
**Join Column**: geography_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Geography

---

## Business Description

Each booking transaction is associated with a specific geographic sales territory where the booking was recorded. Multiple booking transactions can be associated with the same geography. This relationship enables analysis across a three-level geographic hierarchy: region, theater, and country.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.geography_key = geographies.geography_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid geography record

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

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by geography
- [Booking Count](../measures/booking-count.md) - Transaction volume by geography
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by geography
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by geography
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by geography

---

## Related Domains

- [Geography Management](../domains/geography-management.md) - Primary domain for geographic analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by geographic territory

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Geography →](../entities/geography.md)
