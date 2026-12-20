---
title: Entities Index
type: index
description: Index of all business entities in the sales bookings and revenue analytics knowledge bundle
resource: entities
tags: [okf, entities, index]
timestamp: 2026-07-28T00:00:00Z
---

# Entities Index

## Overview

This index catalogs all business entities in the sales bookings and revenue analytics semantic model.

---

## Fact Entity

### [Bookings](bookings.md)

Central fact entity capturing individual completed sales booking transactions and their associated financial measures, quantities, renewal status, and links to related business dimensions.

**Primary Key**: booking_id  
**Source**: quotetobooking.fact_bookings

---

## Dimension Entities

### [Customers](customers.md)

Stores descriptive information about customers that place orders, including identity, segment, industry, account tier, and headquarters location.

**Primary Key**: customer_key  
**Source**: quotetobooking.dim_customer

### [Products](products.md)

Stores descriptive information about products and offers sold to customers, including product identity, family, technology domain, offer type, and business entity.

**Primary Key**: product_key  
**Source**: quotetobooking.dim_product

### [Partners](partners.md)

Stores information about direct and indirect sales partners involved in fulfilling customer bookings, including partner identity, type, tier, and route to market.

**Primary Key**: partner_key  
**Source**: quotetobooking.dim_partner

### [Geographies](geographies.md)

Stores geographic sales territory attributes used to analyze bookings by region, theater, and country.

**Primary Key**: geography_key  
**Source**: quotetobooking.dim_geography

### [Sales Representatives](sales-representatives.md)

Stores information about the sales person responsible for managing customer relationships and booking transactions, including role, team, and segment coverage.

**Primary Key**: sales_rep_key  
**Source**: quotetobooking.dim_sales_rep

### [Contracts](contracts.md)

Describes the commercial agreement or service coverage terms associated with a booking, including contract type, duration, renewal behavior, and support coverage level.

**Primary Key**: contract_key  
**Source**: quotetobooking.dim_contract

### [Dates](dates.md)

Provides calendar and fiscal time attributes used to analyze bookings across reporting periods, years, quarters, and months.

**Primary Key**: date_key  
**Source**: quotetobooking.dim_date

---

## Entity Relationships

All dimension entities connect to the central Bookings fact entity through many-to-one relationships:

- [Bookings to Contracts](../relationships/bookings-to-contracts.md)
- [Bookings to Customers](../relationships/bookings-to-customers.md)
- [Bookings to Dates](../relationships/bookings-to-dates.md)
- [Bookings to Geographies](../relationships/bookings-to-geographies.md)
- [Bookings to Partners](../relationships/bookings-to-partners.md)
- [Bookings to Products](../relationships/bookings-to-products.md)
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md)

---

## Entity Summary

| Entity | Type | Primary Key | Source Table |
|--------|------|-------------|--------------|
| [Bookings](bookings.md) | Fact | booking_id | quotetobooking.fact_bookings |
| [Customers](customers.md) | Dimension | customer_key | quotetobooking.dim_customer |
| [Products](products.md) | Dimension | product_key | quotetobooking.dim_product |
| [Partners](partners.md) | Dimension | partner_key | quotetobooking.dim_partner |
| [Geographies](geographies.md) | Dimension | geography_key | quotetobooking.dim_geography |
| [Sales Representatives](sales-representatives.md) | Dimension | sales_rep_key | quotetobooking.dim_sales_rep |
| [Contracts](contracts.md) | Dimension | contract_key | quotetobooking.dim_contract |
| [Dates](dates.md) | Dimension | date_key | quotetobooking.dim_date |

---

## Navigation

- [Back to Main Index](../index.md)
- [Semantic Summary](../semantic_summary.md)
- [Domains Index](../domains/index.md)
- [Relationships Index](../relationships/index.md)
- [Measures Index](../measures/index.md)
- [Glossary Index](../glossary/index.md)
