---
title: Bookings to Geographies
type: relationship
description: Many-to-one relationship connecting booking transactions to geography dimension
resource: relationships
tags: [okf, relationship, bookings, geographies, territories]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Geographies

## Business Description

This relationship connects booking transactions to their associated geographic sales territories. Each booking transaction is associated with one geography, which provides regional, theater, and country attributes for geographic analysis.

This relationship enables analysis of booking performance by geographic location, sales territories, and regional hierarchies.

---

## Relationship Details

**Relationship Name**: bookings_to_geographies

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Geographies](../entities/geographies.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one geography

---

## Technical Mapping

**Join Condition**:
```
bookings.geography_key = geographies.geography_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_geography

**Join Keys**:
- **Left (Bookings)**: geography_key
- **Right (Geographies)**: geography_key

---

## Business Use Cases

### Regional Performance Analysis

Analyze booking performance by region:
- Compare booking amounts across Americas, EMEA, and APJC
- Track regional booking trends over time
- Evaluate regional growth rates and market penetration

### Theater Analysis

Evaluate theater-level performance:
- Compare booking amounts across theaters within regions
- Track theater-specific booking trends
- Identify high-performing and underperforming theaters

### Country Analysis

Assess country-level performance:
- Identify top-performing countries by booking amount
- Track country-specific booking trends
- Analyze country market opportunities

### Territory Management

Support sales territory planning:
- Analyze territory coverage and performance
- Identify territory expansion opportunities
- Evaluate territory assignment effectiveness

---

## Analytical Queries

### Booking Amount by Region

```sql
SELECT 
    geographies.region,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN geographies ON bookings.geography_key = geographies.geography_key
GROUP BY geographies.region
ORDER BY total_booking_amount DESC
```

### Top Countries by Booking Amount

```sql
SELECT 
    geographies.country,
    geographies.region,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN geographies ON bookings.geography_key = geographies.geography_key
GROUP BY geographies.country, geographies.region
ORDER BY total_booking_amount DESC
LIMIT 10
```

### Theater Performance within Region

```sql
SELECT 
    geographies.region,
    geographies.theater,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN geographies ON bookings.geography_key = geographies.geography_key
GROUP BY geographies.region, geographies.theater
ORDER BY geographies.region, total_booking_amount DESC
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Sales Territory — Geographic area assigned to sales teams
- Regional Performance — Performance metrics by geographic region
- Theater — Intermediate geographic grouping

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Booking Count](../measures/booking-count.md)
- [Average Booking Value USD](../measures/average-booking-value-usd.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Geographies Entity](../entities/geographies.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_geographies
- **Source Entity**: bookings
- **Target Entity**: geographies
- **Relationship Type**: many_to_one
- **Join Key**: geography_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_geography
