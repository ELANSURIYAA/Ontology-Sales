---
title: Bookings to Partners
type: relationship
description: Many-to-one relationship connecting booking transactions to partner dimension
resource: relationships
tags: [okf, relationship, bookings, partners, channel]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Partners

## Business Description

This relationship connects booking transactions to the sales partners involved in fulfilling customer bookings. Each booking transaction is associated with one partner organization, which provides context about the partner type, tier, and route to market.

This relationship enables analysis of booking performance by partner characteristics, channel strategies, and partner program effectiveness.

---

## Relationship Details

**Relationship Name**: bookings_to_partners

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Partners](../entities/partners.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one partner

---

## Technical Mapping

**Join Condition**:
```
bookings.partner_key = partners.partner_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_partner

**Join Keys**:
- **Left (Bookings)**: partner_key
- **Right (Partners)**: partner_key

---

## Business Use Cases

### Partner Performance Analysis

Analyze booking performance by partner:
- Identify top-performing partners by booking amount
- Track partner booking trends over time
- Compare partner performance across regions and products

### Channel Effectiveness Analysis

Evaluate channel effectiveness by partner type:
- Compare booking amounts across distributors, resellers, and systems integrators
- Track direct vs. indirect channel performance
- Analyze channel mix trends

### Partner Tier Analysis

Assess partner program effectiveness:
- Compare booking amounts by partner tier
- Track partner tier progression and performance
- Evaluate tier-based incentive effectiveness

### Route to Market Analysis

Analyze channel strategy effectiveness:
- Compare booking amounts by route to market
- Track channel mix trends over time
- Evaluate route to market preferences by product and customer

---

## Analytical Queries

### Top Partners by Booking Amount

```sql
SELECT 
    partners.partner_name,
    partners.partner_type,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN partners ON bookings.partner_key = partners.partner_key
GROUP BY partners.partner_name, partners.partner_type
ORDER BY total_booking_amount DESC
LIMIT 10
```

### Booking Amount by Partner Type

```sql
SELECT 
    partners.partner_type,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN partners ON bookings.partner_key = partners.partner_key
GROUP BY partners.partner_type
ORDER BY total_booking_amount DESC
```

### Route to Market Performance

```sql
SELECT 
    partners.route_to_market,
    SUM(bookings.booking_amount_usd) AS total_booking_amount,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount
FROM bookings
JOIN partners ON bookings.partner_key = partners.partner_key
GROUP BY partners.route_to_market
ORDER BY total_booking_amount DESC
```

---

## Related Concepts

- [Route to Market](../glossary/route-to-market.md) — Sales channel path through which products are sold
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Partner Program — Partner engagement and incentive program
- Channel Strategy — Go-to-market channel approach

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
- [Partners Entity](../entities/partners.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Route to Market Glossary](../glossary/route-to-market.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_partners
- **Source Entity**: bookings
- **Target Entity**: partners
- **Relationship Type**: many_to_one
- **Join Key**: partner_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_partner
