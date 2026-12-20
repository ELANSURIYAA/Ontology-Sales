---
title: Sales Representatives
type: entity
description: Dimension entity storing information about sales persons responsible for managing customer relationships
resource: entities
tags: [okf, entity, dimension, sales-representatives, sales-team]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Representatives

## Business Definition

The Sales Representatives entity stores information about the sales person responsible for managing customer relationships and booking transactions, including role, team, and segment coverage. This dimension enables analysis of booking transactions by sales representative characteristics, team structure, and segment assignments.

Each sales representative record represents a unique sales person with associated business attributes used for sales performance management, quota tracking, and territory assignment.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_sales_rep

**Source Columns**:
- sales_rep_key
- rep_id
- rep_name
- sales_role
- sales_team
- segment_covered

---

## Attributes

### Surrogate Key

- **sales_rep_key** — Surrogate key that uniquely identifies a sales representative record in the sales representative dimension

### Business Identifiers

- **rep_id** — Business identifier assigned to the sales representative
- **rep_name** — Full name of the sales representative

### Organizational Attributes

- **sales_role** — Job role or selling responsibility of the sales representative
- **sales_team** — Team or organizational unit the sales representative belongs to

### Coverage Attributes

- **segment_covered** — Customer segment or market segment covered by the sales representative

---

## Primary Keys

- **sales_rep_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) — Many bookings can be associated with one sales representative

---

## Measures

All booking-related measures can be analyzed by sales representative attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by sales representative
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by sales representative
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by sales representative
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by sales representative
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value by sales representative
- [Distinct Order Count](../measures/distinct-order-count.md) — Count of distinct orders by sales representative

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with sales representatives
- Sales Quota — Revenue target assigned to sales representative
- Sales Territory — Geographic or account territory assigned to sales representative
- Sales Performance — Effectiveness metrics for sales representatives

---

## Business Rules

1. **Unique Sales Rep Key**: Each sales representative record must have a unique sales_rep_key
2. **Business Identifier**: rep_id should be unique and non-null
3. **Representative Name**: rep_name should be non-null and represent the full name of the sales person
4. **Sales Role**: sales_role should contain valid job role classifications
5. **Sales Team**: sales_team should represent valid organizational units or teams
6. **Segment Coverage**: segment_covered should represent valid customer or market segments

---

## Usage Guidelines

### Sales Representative Performance Analysis

Analyze booking performance by sales representative:
- Identify top-performing sales representatives by booking amount
- Track individual sales representative booking trends over time
- Compare sales representative performance against quotas

### Sales Role Analysis

Evaluate performance by sales role:
- Compare booking amounts across different sales roles
- Track role-specific booking trends
- Analyze role effectiveness by customer segment

### Sales Team Analysis

Assess team-level performance:
- Compare booking amounts across sales teams
- Track team booking trends
- Evaluate team composition and effectiveness

### Segment Coverage Analysis

Analyze segment coverage effectiveness:
- Compare booking amounts by segment covered
- Track segment-specific sales representative performance
- Evaluate segment assignment effectiveness

### Sales Capacity Planning

Support sales capacity and territory planning:
- Analyze sales representative productivity
- Identify capacity constraints
- Optimize territory and account assignments

---

## Analytical Use Cases

1. **Top Performer Analysis** — Identify highest-performing sales representatives by booking amount, ACV, or TCV
2. **Quota Attainment** — Track sales representative performance against quotas
3. **Sales Team Performance** — Compare team-level booking performance
4. **Role Effectiveness** — Evaluate effectiveness of different sales roles
5. **Segment Coverage** — Assess segment coverage and assignment effectiveness
6. **Sales Productivity** — Measure average booking value and deal count per sales representative
7. **Sales Capacity Planning** — Identify hiring needs based on booking volumes
8. **Territory Optimization** — Optimize territory assignments based on performance
9. **Sales Coaching** — Identify coaching opportunities based on performance gaps
10. **Compensation Analysis** — Support sales compensation and incentive planning

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Sales Representatives Relationship](../relationships/bookings-to-sales-representatives.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: sales_representatives
- **Entity Type**: Dimension
- **Primary Key**: sales_rep_key
- **Attribute Count**: 6
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_sales_rep
- **Related Fact**: bookings
