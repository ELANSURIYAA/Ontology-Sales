---
title: Bookings to Customers
type: relationship
description: Links booking transactions to customer dimension for customer-based analysis
resource: relationships
tags: [okf, relationship, bookings, customer]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Customers

## Relationship Overview

This relationship links booking transactions to the customer dimension, enabling analysis of bookings by customer segment, industry, account tier, and headquarters location.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: customer_key

---

## Target Entity

**Entity**: [Customer](../entities/customer.md)  
**Dataset**: customers  
**Source Table**: quotetobooking.dim_customer  
**Join Column**: customer_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Customer

---

## Business Description

Each booking transaction is associated with a specific customer organization that placed the order. Multiple booking transactions can be associated with the same customer, representing repeat purchases and ongoing business relationships.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.customer_key = customers.customer_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid customer record

---

## Analytical Use Cases

1. **Customer Segmentation Analysis** - Analyze booking performance by market segment
2. **Industry Analysis** - Compare performance across industry verticals
3. **Account Tier Analysis** - Evaluate strategic vs standard account performance
4. **Customer Revenue Analysis** - Measure revenue contribution by customer
5. **Geographic Customer Analysis** - Analyze customer distribution by headquarters location
6. **Customer Concentration** - Assess revenue concentration across customer base

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by customer
- [Booking Count](../measures/booking-count.md) - Transaction volume by customer
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by customer
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by customer
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by customer

---

## Related Domains

- [Customer Management](../domains/customer-management.md) - Primary domain for customer analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by customer

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Customer →](../entities/customer.md)
