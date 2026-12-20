---
title: Bookings to Sales Representatives
type: relationship
description: Links booking transactions to sales representative dimension for sales rep performance analysis
resource: relationships
tags: [okf, relationship, bookings, sales-representative]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Sales Representatives

## Relationship Overview

This relationship links booking transactions to the sales representative dimension, enabling analysis of bookings by sales rep, sales role, sales team, and segment coverage.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: sales_rep_key

---

## Target Entity

**Entity**: [Sales Representative](../entities/sales-representative.md)  
**Dataset**: sales_representatives  
**Source Table**: quotetobooking.dim_sales_rep  
**Join Column**: sales_rep_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Sales Representative

---

## Business Description

Each booking transaction is associated with a specific sales representative who was responsible for the transaction. Multiple booking transactions can be associated with the same sales rep. This relationship enables individual and team sales performance measurement.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.sales_rep_key = sales_representatives.sales_rep_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid sales representative record

---

## Analytical Use Cases

1. **Sales Rep Performance Analysis** - Measure individual representative booking and revenue performance
2. **Sales Team Performance** - Analyze team-level productivity and results
3. **Sales Role Analysis** - Compare performance across different sales roles
4. **Coverage Analysis** - Evaluate sales coverage by customer segment
5. **Productivity Analysis** - Measure booking volume and average deal size by rep
6. **Quota Attainment** - Track performance against sales targets
7. **Sales Capacity Planning** - Assess sales resource needs and allocation
8. **Compensation Analysis** - Support sales compensation and incentive programs

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by sales rep
- [Booking Count](../measures/booking-count.md) - Transaction volume by sales rep
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by sales rep
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by sales rep
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by sales rep
- [Distinct Order Count](../measures/distinct-order-count.md) - Distinct orders by sales rep

---

## Related Domains

- [Sales Operations](../domains/sales-operations.md) - Primary domain for sales rep analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by sales rep

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Sales Representative →](../entities/sales-representative.md)
