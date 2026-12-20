---
title: Partners
type: entity
description: Dimension entity storing information about direct and indirect sales partners
resource: entities
tags: [okf, entity, dimension, partners, channel]
timestamp: 2026-07-28T00:00:00Z
---

# Partners

## Business Definition

The Partners entity stores information about direct and indirect sales partners involved in fulfilling customer bookings, including partner identity, type, tier, and route to market. This dimension enables analysis of booking transactions by partner characteristics, channel strategies, and partner program effectiveness.

Each partner record represents a unique partner organization with associated business attributes used for channel management, partner performance analysis, and route-to-market optimization.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_partner

**Source Columns**:
- partner_key
- partner_id
- partner_name
- partner_type
- partner_tier
- route_to_market

---

## Attributes

### Surrogate Key

- **partner_key** — Surrogate key that uniquely identifies a partner record in the partner dimension

### Business Identifiers

- **partner_id** — Business identifier assigned to the partner organization
- **partner_name** — Official name of the partner organization

### Partner Classification Attributes

- **partner_type** — Classification of the partner, such as distributor, reseller, systems integrator, or direct channel
- **partner_tier** — Program tier or status level assigned to the partner

### Channel Attributes

- **route_to_market** — Sales channel path through which the product or service is sold to the customer

---

## Primary Keys

- **partner_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Partners](../relationships/bookings-to-partners.md) — Many bookings can be associated with one partner

---

## Measures

All booking-related measures can be analyzed by partner attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by partner
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by partner
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by partner
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by partner
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value by partner

---

## Related Concepts

- [Route to Market](../glossary/route-to-market.md) — Sales channel path through which products are sold
- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with partners
- Partner Program — Partner engagement and incentive program
- Channel Strategy — Go-to-market channel approach

---

## Business Rules

1. **Unique Partner Key**: Each partner record must have a unique partner_key
2. **Business Identifier**: partner_id should be unique and non-null
3. **Partner Name**: partner_name should be non-null and represent the official organization name
4. **Partner Type**: partner_type should contain valid classifications (e.g., distributor, reseller, systems integrator, direct channel)
5. **Partner Tier**: partner_tier should represent valid program tier levels
6. **Route to Market**: route_to_market should represent valid channel paths

---

## Usage Guidelines

### Partner Performance Analysis

Analyze booking performance by partner:
- Identify top-performing partners by booking amount
- Track partner booking trends over time
- Compare partner performance across regions

### Partner Type Analysis

Evaluate channel effectiveness by partner type:
- Compare booking amounts across distributors, resellers, and systems integrators
- Track direct vs. indirect channel performance
- Analyze partner type preferences by customer segment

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

### Partner Segmentation

Build comprehensive partner profiles:
- Combine partner type, tier, and route to market attributes
- Identify ideal partner profiles
- Target similar partners for recruitment

---

## Analytical Use Cases

1. **Top Partner Analysis** — Identify highest-value partners by booking amount, ACV, or TCV
2. **Channel Mix Analysis** — Analyze direct vs. indirect channel performance
3. **Partner Type Performance** — Compare distributor, reseller, and systems integrator effectiveness
4. **Partner Tier Effectiveness** — Evaluate partner program tier performance
5. **Route to Market Optimization** — Identify most effective sales channel paths
6. **Partner Recruitment** — Identify gaps in partner coverage by geography or product
7. **Partner Retention** — Track partner engagement and booking trends
8. **Channel Conflict Analysis** — Identify potential channel conflicts
9. **Partner Incentive Analysis** — Evaluate effectiveness of partner incentive programs
10. **Geographic Partner Coverage** — Assess partner coverage by region and country

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Partners Relationship](../relationships/bookings-to-partners.md)
- [Route to Market Glossary](../glossary/route-to-market.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: partners
- **Entity Type**: Dimension
- **Primary Key**: partner_key
- **Attribute Count**: 6
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_partner
- **Related Fact**: bookings
