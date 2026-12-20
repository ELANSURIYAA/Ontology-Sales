---
title: Entities Index
type: index
description: Index of all business entities in the sales bookings and revenue analytics semantic model
resource: entities
tags: [okf, entities, business, index]
timestamp: 2026-07-28T00:00:00Z
---

# Business Entities Index

## Overview

This index catalogs all business entities in the sales bookings and revenue analytics semantic model. The model implements a star schema with one fact entity and seven dimension entities.

---

## Fact Entity

### [Booking Transaction](./booking-transaction.md)
**Type**: Fact  
**Description**: Individual completed sales booking transactions with financial measures, quantities, and dimensional links  
**Source**: quotetobooking.fact_bookings  
**Primary Key**: booking_id  
**Grain**: Individual booking transaction

---

## Dimension Entities

### [Customer](./customer.md)
**Type**: Dimension  
**Description**: Customer organizations placing orders with segmentation and location attributes  
**Source**: quotetobooking.dim_customer  
**Primary Key**: customer_key  
**Business Key**: customer_id

---

### [Product](./product.md)
**Type**: Dimension  
**Description**: Products and service offerings sold with classification and portfolio attributes  
**Source**: quotetobooking.dim_product  
**Primary Key**: product_key  
**Business Key**: product_id

---

### [Partner](./partner.md)
**Type**: Dimension  
**Description**: Direct and indirect sales partners with channel and program attributes  
**Source**: quotetobooking.dim_partner  
**Primary Key**: partner_key  
**Business Key**: partner_id

---

### [Geography](./geography.md)
**Type**: Dimension  
**Description**: Geographic sales territories with region, theater, and country attributes  
**Source**: quotetobooking.dim_geography  
**Primary Key**: geography_key

---

### [Sales Representative](./sales-representative.md)
**Type**: Dimension  
**Description**: Sales personnel with role, team, and coverage attributes  
**Source**: quotetobooking.dim_sales_rep  
**Primary Key**: sales_rep_key  
**Business Key**: rep_id

---

### [Contract](./contract.md)
**Type**: Dimension  
**Description**: Commercial agreements with type, term, and coverage attributes  
**Source**: quotetobooking.dim_contract  
**Primary Key**: contract_key

---

### [Date](./date.md)
**Type**: Dimension  
**Description**: Calendar and fiscal time periods for temporal analysis  
**Source**: quotetobooking.dim_date  
**Primary Key**: date_key

---

## Entity Relationships

### Star Schema Structure

```
Booking Transaction (Fact)
├── → Customer (Dimension)
├── → Product (Dimension)
├── → Partner (Dimension)
├── → Geography (Dimension)
├── → Sales Representative (Dimension)
├── → Contract (Dimension)
└── → Date (Dimension)
```

---

## Entity Catalog by Domain

### Sales Analytics Domain
- [Booking Transaction](./booking-transaction.md)

### Customer Management Domain
- [Customer](./customer.md)

### Product Management Domain
- [Product](./product.md)

### Partner Management Domain
- [Partner](./partner.md)

### Geography Management Domain
- [Geography](./geography.md)

### Sales Operations Domain
- [Sales Representative](./sales-representative.md)

### Contract Management Domain
- [Contract](./contract.md)

### Time Intelligence Domain
- [Date](./date.md)

---

## Entity Attribute Summary

| Entity | Attributes | Primary Key | Foreign Keys | Measures |
|--------|-----------|-------------|--------------|----------|
| Booking Transaction | 17 | booking_id | 7 | 7 |
| Customer | 7 | customer_key | 0 | 0 |
| Product | 7 | product_key | 0 | 0 |
| Partner | 6 | partner_key | 0 | 0 |
| Geography | 4 | geography_key | 0 | 0 |
| Sales Representative | 6 | sales_rep_key | 0 | 0 |
| Contract | 5 | contract_key | 0 | 0 |
| Date | 7 | date_key | 0 | 0 |

---

## Navigation

- [← Back to Main Index](../index.md)
- [← Back to Semantic Summary](../semantic_summary.md)
- [View Domains →](../domains/index.md)
- [View Relationships →](../relationships/index.md)
- [View Measures →](../measures/index.md)
