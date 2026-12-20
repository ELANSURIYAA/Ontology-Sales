---
title: Bookings to Partners
type: relationship
description: Links booking transactions to partner dimension for channel-based analysis
resource: relationships
tags: [okf, relationship, bookings, partner, channel]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Partners

## Relationship Overview

This relationship links booking transactions to the partner dimension, enabling analysis of bookings by partner type, partner tier, and route-to-market channel.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: partner_key

---

## Target Entity

**Entity**: [Partner](../entities/partner.md)  
**Dataset**: partners  
**Source Table**: quotetobooking.dim_partner  
**Join Column**: partner_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Partner

---

## Business Description

Each booking transaction is associated with a specific sales partner that facilitated the transaction. Multiple booking transactions can be associated with the same partner. This relationship enables channel partner performance analysis and route-to-market effectiveness evaluation.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.partner_key = partners.partner_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid partner record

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

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by partner
- [Booking Count](../measures/booking-count.md) - Transaction volume by partner
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by partner
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by partner
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by partner

---

## Related Domains

- [Partner Management](../domains/partner-management.md) - Primary domain for partner analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by partner and channel

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Partner →](../entities/partner.md)
