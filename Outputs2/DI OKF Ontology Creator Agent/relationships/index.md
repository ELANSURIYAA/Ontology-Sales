---
title: Relationships Index
type: index
description: Index of all relationships in the sales bookings and revenue analytics knowledge bundle
resource: relationships
tags: [okf, relationships, index]
timestamp: 2026-07-28T00:00:00Z
---

# Relationships Index

## Overview

This index catalogs all relationships in the sales bookings and revenue analytics semantic model. All relationships follow a star schema pattern with the Bookings fact entity at the center connecting to dimension entities.

---

## Fact-to-Dimension Relationships

### [Bookings to Contracts](bookings-to-contracts.md)

Many-to-one relationship connecting booking transactions to contract dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Contracts](../entities/contracts.md)  
**Cardinality**: Many-to-One  
**Join Key**: contract_key

---

### [Bookings to Customers](bookings-to-customers.md)

Many-to-one relationship connecting booking transactions to customer dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Customers](../entities/customers.md)  
**Cardinality**: Many-to-One  
**Join Key**: customer_key

---

### [Bookings to Dates](bookings-to-dates.md)

Many-to-one relationship connecting booking transactions to date dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Dates](../entities/dates.md)  
**Cardinality**: Many-to-One  
**Join Key**: date_key

---

### [Bookings to Geographies](bookings-to-geographies.md)

Many-to-one relationship connecting booking transactions to geography dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Geographies](../entities/geographies.md)  
**Cardinality**: Many-to-One  
**Join Key**: geography_key

---

### [Bookings to Partners](bookings-to-partners.md)

Many-to-one relationship connecting booking transactions to partner dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Partners](../entities/partners.md)  
**Cardinality**: Many-to-One  
**Join Key**: partner_key

---

### [Bookings to Products](bookings-to-products.md)

Many-to-one relationship connecting booking transactions to product dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Products](../entities/products.md)  
**Cardinality**: Many-to-One  
**Join Key**: product_key

---

### [Bookings to Sales Representatives](bookings-to-sales-representatives.md)

Many-to-one relationship connecting booking transactions to sales representative dimension.

**Source Entity**: [Bookings](../entities/bookings.md)  
**Target Entity**: [Sales Representatives](../entities/sales-representatives.md)  
**Cardinality**: Many-to-One  
**Join Key**: sales_rep_key

---

## Relationship Summary

| Relationship | Source | Target | Type | Join Key |
|--------------|--------|--------|------|----------|
| [Bookings to Contracts](bookings-to-contracts.md) | Bookings | Contracts | Many-to-One | contract_key |
| [Bookings to Customers](bookings-to-customers.md) | Bookings | Customers | Many-to-One | customer_key |
| [Bookings to Dates](bookings-to-dates.md) | Bookings | Dates | Many-to-One | date_key |
| [Bookings to Geographies](bookings-to-geographies.md) | Bookings | Geographies | Many-to-One | geography_key |
| [Bookings to Partners](bookings-to-partners.md) | Bookings | Partners | Many-to-One | partner_key |
| [Bookings to Products](bookings-to-products.md) | Bookings | Products | Many-to-One | product_key |
| [Bookings to Sales Representatives](bookings-to-sales-representatives.md) | Bookings | Sales Representatives | Many-to-One | sales_rep_key |

---

## Semantic Model Pattern

The semantic model follows a **star schema** pattern:

- **Central Fact**: [Bookings](../entities/bookings.md)
- **Dimension Count**: 7
- **Relationship Type**: All relationships are many-to-one from fact to dimensions
- **Join Pattern**: Foreign key joins from bookings to dimension tables

---

## Navigation

- [Back to Main Index](../index.md)
- [Semantic Summary](../semantic_summary.md)
- [Domains Index](../domains/index.md)
- [Entities Index](../entities/index.md)
- [Measures Index](../measures/index.md)
- [Glossary Index](../glossary/index.md)
