---
title: Bookings to Dates
type: relationship
description: Links booking transactions to date dimension for time-based analysis
resource: relationships
tags: [okf, relationship, bookings, date, time]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Dates

## Relationship Overview

This relationship links booking transactions to the date dimension, enabling time-based analysis of bookings across calendar and fiscal periods, years, quarters, and months.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: date_key

---

## Target Entity

**Entity**: [Date](../entities/date.md)  
**Dataset**: dates  
**Source Table**: quotetobooking.dim_date  
**Join Column**: date_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Date

---

## Business Description

Each booking transaction is associated with a specific booking date that represents when the transaction was completed. Multiple booking transactions can occur on the same date. This relationship enables temporal analysis across both calendar and fiscal time hierarchies.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.date_key = dates.date_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid date record

---

## Analytical Use Cases

1. **Trend Analysis** - Track booking and revenue trends over time
2. **Fiscal Period Reporting** - Report performance by fiscal year, quarter, and period
3. **Year-over-Year Analysis** - Compare performance across calendar or fiscal years
4. **Quarter-over-Quarter Analysis** - Compare quarterly performance trends
5. **Month-over-Month Analysis** - Track monthly performance patterns
6. **Seasonality Analysis** - Identify seasonal booking patterns
7. **Period-to-Date Analysis** - Calculate year-to-date, quarter-to-date metrics

---

## Related Measures

All measures can be analyzed over time:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue trends over time
- [Total ACV USD](../measures/total-acv-usd.md) - ACV trends over time
- [Total TCV USD](../measures/total-tcv-usd.md) - TCV trends over time
- [Booking Count](../measures/booking-count.md) - Transaction volume trends
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal trends
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - New business trends

---

## Related Domains

- [Time Intelligence](../domains/time-intelligence.md) - Primary domain for time-based analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Time-based revenue analysis

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Date →](../entities/date.md)
