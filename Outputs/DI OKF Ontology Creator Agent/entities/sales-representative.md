---
title: Sales Representative
type: entity
description: Sales personnel with role, team, and coverage attributes
resource: entities
tags: [okf, entity, dimension, sales, representative, team]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Representative

## Business Definition

The Sales Representative entity stores information about the sales person responsible for managing customer relationships and booking transactions, including role, team, and segment coverage. It enables sales team management and individual performance measurement.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_sales_rep  
**Entity Type**: Dimension  
**Primary Key**: sales_rep_key  
**Business Key**: rep_id  
**Type**: Slowly Changing Dimension

---

## Attributes

### Identity Attributes
- **sales_rep_key** - Surrogate key that uniquely identifies a sales representative record in the sales representative dimension
- **rep_id** - Business identifier assigned to the sales representative
- **rep_name** - Full name of the sales representative

### Organization Attributes
- **sales_role** - Job role or selling responsibility of the sales representative
- **sales_team** - Team or organizational unit the sales representative belongs to

### Coverage Attributes
- **segment_covered** - Customer segment or market segment covered by the sales representative

---

## Primary Keys

- **sales_rep_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) - Booking transactions by this sales rep

---

## Measures

Sales representative analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by sales rep
- [Booking Count](../measures/booking-count.md) - Transaction volume by sales rep
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by sales rep
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by sales rep
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by sales rep
- [Distinct Order Count](../measures/distinct-order-count.md) - Distinct orders by sales rep

---

## Related Concepts

None specific - Sales Representative is a core business entity

---

## Business Rules

1. Each sales representative must have a unique sales_rep_key (surrogate key)
2. Each sales representative must have a unique rep_id (business key)
3. Rep name is required for all sales rep records
4. Sales role defines the representative's selling responsibility
5. Sales team indicates organizational unit assignment
6. Segment covered indicates the customer segment focus
7. Sales reps may cover multiple customer segments over time
8. Sales rep records may change over time (slowly changing dimension)

---

## Sales Organization Hierarchy

```
Sales Team (Organizational Unit)
└── Sales Role (Job Function)
    └── Sales Representative (Individual)
        └── Segment Covered (Customer Focus)
```

---

## Sales Roles

Common sales role classifications:
- Account Executive
- Account Manager
- Inside Sales Representative
- Field Sales Representative
- Sales Engineer
- Channel Account Manager
- Territory Manager
- Enterprise Account Executive

---

## Segment Coverage

Sales representatives typically cover specific customer segments:
- Enterprise
- Service Provider
- Public Sector
- Commercial
- Small/Medium Business

---

## Data Quality Rules

- sales_rep_key must be unique and not null
- rep_id must be unique and not null
- rep_name must not be null
- sales_role should be populated for organizational analysis
- sales_team should be populated for team analysis
- segment_covered should be populated for coverage analysis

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

## Related Domains

- [Sales Operations](../domains/sales-operations.md) - Primary domain for sales rep analytics
- [Sales Analytics](../domains/sales-analytics.md) - Sales rep dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by sales rep

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Sales Operations Domain →](../domains/sales-operations.md)
- [View Related Relationships →](../relationships/bookings-to-sales-representatives.md)
