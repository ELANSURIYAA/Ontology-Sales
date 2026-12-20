---
title: Sales Operations Domain
type: domain
description: Sales team management, representative performance, and sales coverage
resource: domains
tags: [okf, domain, sales, operations, representative, team]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Operations Domain

## Business Description

The Sales Operations domain encompasses sales team management, representative performance measurement, and sales coverage analytics. It provides information about sales personnel responsible for managing customer relationships and booking transactions, including role, team assignment, and segment coverage.

---

## Business Purpose

This domain enables organizations to:

- Track and analyze sales representative performance
- Manage sales team organization and coverage
- Measure individual and team productivity
- Support sales capacity planning and resource allocation
- Analyze sales coverage by segment and territory
- Enable sales performance management and compensation

---

## Related Entities

### Primary Entity
- [Sales Representative](../entities/sales-representative.md) - Sales personnel with role, team, and coverage attributes

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Sales rep booking activity and performance
- [Customer](../entities/customer.md) - Customer accounts managed by sales reps
- [Geography](../entities/geography.md) - Sales rep territory coverage

---

## Related Measures

Sales representative analysis uses measures from the Sales Analytics and Revenue Management domains:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by sales rep
- [Booking Count](../measures/booking-count.md) - Transaction volume by sales rep
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by sales rep
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by sales rep
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by sales rep
- [Distinct Order Count](../measures/distinct-order-count.md) - Distinct orders by sales rep

---

## Related Relationships

- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) - Links booking transactions to sales rep dimension

---

## Sales Representative Attributes

### Identity
- **Rep ID** - Business identifier for sales representative
- **Rep Name** - Full name of sales representative

### Organization
- **Sales Role** - Job role or selling responsibility
- **Sales Team** - Team or organizational unit assignment

### Coverage
- **Segment Covered** - Customer segment or market segment covered by the representative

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

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_sales_rep  
**Primary Key**: sales_rep_key  
**Business Key**: rep_id  
**Type**: Slowly Changing Dimension

---

## Business Rules

1. Each sales representative must have a unique sales_rep_key (surrogate key)
2. Each sales representative must have a unique rep_id (business key)
3. Rep name is required for all sales rep records
4. Sales role defines the representative's selling responsibility
5. Sales team indicates organizational unit assignment
6. Segment covered indicates the customer segment focus
7. Sales reps may cover multiple customer segments over time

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

---

## Segment Coverage

Sales representatives typically cover specific customer segments:
- Enterprise
- Service Provider
- Public Sector
- Commercial
- Small/Medium Business

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Sales rep dimension for booking analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Revenue by sales rep
- [Customer Management](./customer-management.md) - Sales rep customer relationships
- [Geography Management](./geography-management.md) - Sales rep territory coverage
- [Partner Management](./partner-management.md) - Sales rep partner collaboration
- [Product Management](./product-management.md) - Sales rep product specialization

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Sales Representative Entity →](../entities/sales-representative.md)
- [View Related Relationships →](../relationships/index.md)
