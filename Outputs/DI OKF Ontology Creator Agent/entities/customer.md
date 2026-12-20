---
title: Customer
type: entity
description: Customer organizations placing orders with segmentation and location attributes
resource: entities
tags: [okf, entity, dimension, customer, segment]
timestamp: 2026-07-28T00:00:00Z
---

# Customer

## Business Definition

The Customer entity stores descriptive information about customers that place orders, including identity, segment, industry, account tier, and headquarters location. It enables customer segmentation and analysis across multiple business dimensions.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_customer  
**Entity Type**: Dimension  
**Primary Key**: customer_key  
**Business Key**: customer_id  
**Type**: Slowly Changing Dimension

---

## Attributes

### Identity Attributes
- **customer_key** - Surrogate key that uniquely identifies a customer record in the customer dimension
- **customer_id** - Business identifier assigned to the customer account
- **customer_name** - Official name of the customer organization

### Segmentation Attributes
- **segment** - Market segment the customer belongs to, such as Enterprise, Service Provider, or Public Sector
- **industry** - Industry classification of the customer organization
- **account_tier** - Strategic importance or service tier assigned to the customer account

### Location Attributes
- **hq_country** - Country where the customer organization's headquarters is located
- **hq_region** - Broad geographic region of the customer organization's headquarters

---

## Primary Keys

- **customer_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Customers](../relationships/bookings-to-customers.md) - Booking transactions for this customer

---

## Measures

Customer analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by customer
- [Booking Count](../measures/booking-count.md) - Transaction volume by customer
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by customer
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by customer
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by customer

---

## Related Concepts

- [Account Tier](../glossary/account-tier.md) - Strategic importance or service tier assigned to customer accounts

---

## Business Rules

1. Each customer must have a unique customer_key (surrogate key)
2. Each customer must have a unique customer_id (business key)
3. Customer name is required for all customer records
4. Segment classification is mandatory for customer segmentation
5. Account tier indicates strategic importance and service level
6. HQ location attributes support geographic customer analysis
7. Customer records may change over time (slowly changing dimension)

---

## Customer Segments

Common customer segment classifications:
- **Enterprise** - Large enterprise organizations
- **Service Provider** - Telecommunications and service provider companies
- **Public Sector** - Government and public sector organizations
- **Commercial** - Mid-market commercial customers
- **Small/Medium Business** - Small and medium-sized businesses

---

## Account Tiers

Common account tier classifications:
- Strategic
- Enterprise
- Corporate
- Standard
- Basic

---

## Data Quality Rules

- customer_key must be unique and not null
- customer_id must be unique and not null
- customer_name must not be null
- segment must be a valid segment value
- account_tier must be a valid tier value

---

## Analytical Use Cases

1. **Customer Segmentation Analysis** - Analyze performance by market segment
2. **Industry Analysis** - Compare performance across industry verticals
3. **Account Tier Analysis** - Evaluate strategic vs standard account performance
4. **Geographic Customer Analysis** - Analyze customer distribution by headquarters location
5. **Customer Revenue Analysis** - Measure revenue contribution by customer
6. **Customer Concentration** - Assess revenue concentration across customer base

---

## Related Domains

- [Customer Management](../domains/customer-management.md) - Primary domain for customer analytics
- [Sales Analytics](../domains/sales-analytics.md) - Customer dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by customer attributes

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Customer Management Domain →](../domains/customer-management.md)
- [View Related Relationships →](../relationships/bookings-to-customers.md)
