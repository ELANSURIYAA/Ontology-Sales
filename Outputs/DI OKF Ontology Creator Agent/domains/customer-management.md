---
title: Customer Management Domain
type: domain
description: Customer segmentation, account management, and customer analytics
resource: domains
tags: [okf, domain, customer, segment, account]
timestamp: 2026-07-28T00:00:00Z
---

# Customer Management Domain

## Business Description

The Customer Management domain encompasses customer segmentation, account management, and customer analytics capabilities. It provides descriptive information about customer organizations including identity, market segment, industry classification, account tier, and headquarters location.

---

## Business Purpose

This domain enables organizations to:

- Segment customers by market segment, industry, and account tier
- Analyze customer characteristics and attributes
- Track customer geographic distribution
- Support account management and customer relationship strategies
- Enable customer-based performance analysis
- Identify strategic account opportunities

---

## Related Entities

### Primary Entity
- [Customer](../entities/customer.md) - Customer organizations placing orders with attributes for segmentation and analysis

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Customer purchasing behavior and transaction history
- [Geography](../entities/geography.md) - Customer headquarters location context

---

## Related Measures

Customer-related analysis uses measures from the Sales Analytics and Revenue Management domains:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by customer
- [Booking Count](../measures/booking-count.md) - Transaction volume by customer
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by customer
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by customer
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size by customer

---

## Related Relationships

- [Bookings to Customers](../relationships/bookings-to-customers.md) - Links booking transactions to customer dimension

---

## Key Business Concepts

- [Account Tier](../glossary/account-tier.md) - Strategic importance or service tier assigned to customer accounts

---

## Customer Segmentation Attributes

### Market Segmentation
- **Segment** - Market segment classification (Enterprise, Service Provider, Public Sector)
- **Industry** - Industry classification of customer organization
- **Account Tier** - Strategic importance or service tier

### Geographic Attributes
- **HQ Country** - Customer headquarters country location
- **HQ Region** - Customer headquarters geographic region

### Identity Attributes
- **Customer ID** - Business identifier for customer account
- **Customer Name** - Official customer organization name

---

## Analytical Use Cases

1. **Customer Segmentation Analysis** - Analyze performance by market segment, industry, and account tier
2. **Account Performance Analysis** - Measure revenue and booking patterns by customer
3. **Geographic Customer Analysis** - Analyze customer distribution and performance by headquarters location
4. **Strategic Account Analysis** - Identify and track high-value customer accounts
5. **Customer Concentration Analysis** - Assess revenue concentration across customer base
6. **Industry Analysis** - Compare performance across different industry verticals
7. **Segment Performance** - Evaluate Enterprise, Service Provider, and Public Sector segment performance

---

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_customer  
**Primary Key**: customer_key  
**Business Key**: customer_id  
**Type**: Slowly Changing Dimension

---

## Business Rules

1. Each customer must have a unique customer_key (surrogate key)
2. Each customer must have a unique customer_id (business key)
3. Customer name is required for all customer records
4. Segment classification is mandatory for customer segmentation
5. Account tier indicates strategic importance and service level
6. HQ location attributes support geographic customer analysis

---

## Customer Hierarchy

```
Customer Organization
├── Segment (Enterprise / Service Provider / Public Sector)
├── Industry (Industry Classification)
├── Account Tier (Strategic Importance)
└── HQ Location
    ├── HQ Region
    └── HQ Country
```

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Customer dimension for booking analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Revenue by customer attributes
- [Geography Management](./geography-management.md) - Customer headquarters location
- [Contract Management](./contract-management.md) - Customer contract relationships
- [Product Management](./product-management.md) - Customer product preferences
- [Partner Management](./partner-management.md) - Customer channel relationships

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Customer Entity →](../entities/customer.md)
- [View Related Relationships →](../relationships/index.md)
