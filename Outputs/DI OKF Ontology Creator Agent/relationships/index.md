---
title: Relationships Index
type: index
description: Index of all relationships in the sales bookings and revenue analytics semantic model
resource: relationships
tags: [okf, relationships, index]
timestamp: 2026-07-28T00:00:00Z
---

# Relationships Index

## Overview

This index catalogs all relationships in the sales bookings and revenue analytics semantic model. The model implements a star schema with seven many-to-one relationships connecting the Booking Transaction fact to dimension entities.

---

## Relationship Catalog

### [Bookings to Contracts](./bookings-to-contracts.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Contract](../entities/contract.md)  
**Join Key**: contract_key  
**Description**: Links booking transactions to contract dimension

---

### [Bookings to Customers](./bookings-to-customers.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Customer](../entities/customer.md)  
**Join Key**: customer_key  
**Description**: Links booking transactions to customer dimension

---

### [Bookings to Dates](./bookings-to-dates.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Date](../entities/date.md)  
**Join Key**: date_key  
**Description**: Links booking transactions to date dimension

---

### [Bookings to Geographies](./bookings-to-geographies.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Geography](../entities/geography.md)  
**Join Key**: geography_key  
**Description**: Links booking transactions to geography dimension

---

### [Bookings to Partners](./bookings-to-partners.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Partner](../entities/partner.md)  
**Join Key**: partner_key  
**Description**: Links booking transactions to partner dimension

---

### [Bookings to Products](./bookings-to-products.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Product](../entities/product.md)  
**Join Key**: product_key  
**Description**: Links booking transactions to product dimension

---

### [Bookings to Sales Representatives](./bookings-to-sales-representatives.md)
**Type**: Many-to-One  
**Source**: [Booking Transaction](../entities/booking-transaction.md)  
**Target**: [Sales Representative](../entities/sales-representative.md)  
**Join Key**: sales_rep_key  
**Description**: Links booking transactions to sales representative dimension

---

## Star Schema Visualization

```
Booking Transaction (Fact)
├── → Contract (via contract_key)
├── → Customer (via customer_key)
├── → Date (via date_key)
├── → Geography (via geography_key)
├── → Partner (via partner_key)
├── → Product (via product_key)
└── → Sales Representative (via sales_rep_key)
```

---

## Relationship Summary

| Relationship | Source Entity | Target Entity | Cardinality | Join Key |
|--------------|---------------|---------------|-------------|----------|
| Bookings to Contracts | Booking Transaction | Contract | Many-to-One | contract_key |
| Bookings to Customers | Booking Transaction | Customer | Many-to-One | customer_key |
| Bookings to Dates | Booking Transaction | Date | Many-to-One | date_key |
| Bookings to Geographies | Booking Transaction | Geography | Many-to-One | geography_key |
| Bookings to Partners | Booking Transaction | Partner | Many-to-One | partner_key |
| Bookings to Products | Booking Transaction | Product | Many-to-One | product_key |
| Bookings to Sales Representatives | Booking Transaction | Sales Representative | Many-to-One | sales_rep_key |

---

## Relationship Types

### Many-to-One Relationships
All relationships in this model are many-to-one, meaning:
- Many booking transactions can reference one dimension record
- Each booking transaction references exactly one record in each dimension
- Dimension records can be referenced by zero or many booking transactions

---

## Referential Integrity

All relationships enforce referential integrity:
- Foreign keys in Booking Transaction must reference valid dimension records
- Dimension records can exist without booking transactions
- Booking transactions cannot exist without valid dimension references

---

## Navigation

- [← Back to Main Index](../index.md)
- [← Back to Semantic Summary](../semantic_summary.md)
- [View Entities →](../entities/index.md)
- [View Domains →](../domains/index.md)
