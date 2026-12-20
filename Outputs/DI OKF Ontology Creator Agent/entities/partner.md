---
title: Partner
type: entity
description: Direct and indirect sales partners with channel and program attributes
resource: entities
tags: [okf, entity, dimension, partner, channel]
timestamp: 2026-07-28T00:00:00Z
---

# Partner

## Business Definition

The Partner entity stores information about direct and indirect sales partners involved in fulfilling customer bookings, including partner identity, type, tier, and route to market. It enables channel partner management and partner performance analysis.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_partner  
**Entity Type**: Dimension  
**Primary Key**: partner_key  
**Business Key**: partner_id  
**Type**: Slowly Changing Dimension

---

## Attributes

### Identity Attributes
- **partner_key** - Surrogate key that uniquely identifies a partner record in the partner dimension
- **partner_id** - Business identifier assigned to the partner organization
- **partner_name** - Official name of the partner organization

### Classification Attributes
- **partner_type** - Classification of the partner, such as distributor, reseller, systems integrator, or direct channel
- **partner_tier** - Program tier or status level assigned to the partner
- **route_to_market** - Sales channel path through which the product or service is sold to the customer

---

## Primary Keys

- **partner_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Partners](../relationships/bookings-to-partners.md) - Booking transactions through this partner

---

## Measures

Partner analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by partner
- [Booking Count](../measures/booking-count.md) - Transaction volume by partner
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by partner
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by partner
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by partner

---

## Related Concepts

- [Route to Market](../glossary/route-to-market.md) - Sales channel path through which products are sold to customers

---

## Business Rules

1. Each partner must have a unique partner_key (surrogate key)
2. Each partner must have a unique partner_id (business key)
3. Partner name is required for all partner records
4. Partner type classifies the channel relationship
5. Partner tier indicates program status and benefits
6. Route to market defines the sales channel path
7. Direct channel represents sales without partner intermediary
8. Partner records may change over time (slowly changing dimension)

---

## Partner Types

Common partner type classifications:
- **Distributor** - Wholesale distribution partners
- **Reseller** - Retail and value-added resellers
- **Systems Integrator** - Solution integration partners
- **Direct Channel** - Direct sales without partner intermediary
- **OEM** - Original equipment manufacturer partners
- **Managed Service Provider** - MSP partners

---

## Partner Tiers

Common partner tier classifications:
- Platinum
- Gold
- Silver
- Bronze
- Authorized
- Registered

---

## Route to Market Classifications

Common route-to-market paths:
- Direct
- Two-Tier (Distributor → Reseller)
- One-Tier (Direct Reseller)
- OEM
- Marketplace

---

## Data Quality Rules

- partner_key must be unique and not null
- partner_id must be unique and not null
- partner_name must not be null
- partner_type must be a valid partner classification
- partner_tier should be populated for program partners
- route_to_market must be a valid channel path

---

## Analytical Use Cases

1. **Partner Performance Analysis** - Measure revenue and booking contribution by partner
2. **Partner Type Analysis** - Compare performance across distributor, reseller, and systems integrator channels
3. **Partner Tier Analysis** - Evaluate performance by partner program tier
4. **Route-to-Market Analysis** - Assess effectiveness of different sales channels
5. **Partner Mix Analysis** - Analyze composition of partner portfolio
6. **Channel Strategy Analysis** - Evaluate direct vs indirect channel performance
7. **Partner Productivity** - Measure average booking value and transaction volume by partner

---

## Related Domains

- [Partner Management](../domains/partner-management.md) - Primary domain for partner analytics
- [Sales Analytics](../domains/sales-analytics.md) - Partner dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by partner and channel

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Partner Management Domain →](../domains/partner-management.md)
- [View Related Relationships →](../relationships/bookings-to-partners.md)
