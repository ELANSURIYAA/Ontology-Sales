---
title: Domains Index
type: index
description: Index of all business domains in the sales bookings and revenue analytics semantic model
resource: domains
tags: [okf, domains, business, index]
timestamp: 2026-07-28T00:00:00Z
---

# Business Domains Index

## Overview

This index catalogs all business domains represented in the sales bookings and revenue analytics semantic model. Each domain represents a distinct area of business capability and contains related entities, measures, and relationships.

---

## Domain Catalog

### [Sales Analytics](./sales-analytics.md)
**Description**: Core sales booking transaction analysis and performance measurement  
**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Key Measures**: Booking Count, Total Booking Amount USD, Average Booking Value USD

---

### [Revenue Management](./revenue-management.md)
**Description**: Revenue recognition, contract value management, and financial metrics  
**Primary Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Key Measures**: Total ACV USD, Total TCV USD, Renewal Booking Amount USD, Net New Booking Amount USD

---

### [Customer Management](./customer-management.md)
**Description**: Customer segmentation, account management, and customer analytics  
**Primary Entity**: [Customer](../entities/customer.md)  
**Key Attributes**: Segment, Industry, Account Tier, HQ Region

---

### [Product Management](./product-management.md)
**Description**: Product portfolio management, offering classification, and product analytics  
**Primary Entity**: [Product](../entities/product.md)  
**Key Attributes**: Product Family, Technology Domain, Offer Type, Business Entity

---

### [Partner Management](./partner-management.md)
**Description**: Channel partner management, route-to-market strategy, and partner performance  
**Primary Entity**: [Partner](../entities/partner.md)  
**Key Attributes**: Partner Type, Partner Tier, Route to Market

---

### [Geography Management](./geography-management.md)
**Description**: Geographic territory management and regional sales analysis  
**Primary Entity**: [Geography](../entities/geography.md)  
**Key Attributes**: Region, Theater, Country

---

### [Sales Operations](./sales-operations.md)
**Description**: Sales team management, representative performance, and sales coverage  
**Primary Entity**: [Sales Representative](../entities/sales-representative.md)  
**Key Attributes**: Sales Role, Sales Team, Segment Covered

---

### [Contract Management](./contract-management.md)
**Description**: Commercial agreement management, service coverage, and contract terms  
**Primary Entity**: [Contract](../entities/contract.md)  
**Key Attributes**: Contract Type, Term Months, Coverage Level, Auto Renew Flag

---

### [Time Intelligence](./time-intelligence.md)
**Description**: Calendar and fiscal period management for time-based analysis  
**Primary Entity**: [Date](../entities/date.md)  
**Key Attributes**: Fiscal Year, Fiscal Quarter, Calendar Year, Month Name

---

## Domain Relationships

### Primary Domains
- **Sales Analytics** - Central fact domain containing booking transactions
- **Revenue Management** - Financial metrics derived from booking transactions

### Supporting Domains
- **Customer Management** - Who is buying
- **Product Management** - What is being sold
- **Partner Management** - Through which channel
- **Geography Management** - Where sales occur
- **Sales Operations** - Who is selling
- **Contract Management** - Under what terms
- **Time Intelligence** - When transactions occur

---

## Cross-Domain Relationships

```
Sales Analytics (Fact)
├── → Customer Management (Who)
├── → Product Management (What)
├── → Partner Management (Channel)
├── → Geography Management (Where)
├── → Sales Operations (Seller)
├── → Contract Management (Terms)
└── → Time Intelligence (When)

Revenue Management
└── → Sales Analytics (Source)
```

---

## Domain Coverage Matrix

| Domain | Entities | Relationships | Measures | Glossary Terms |
|--------|----------|---------------|----------|----------------|
| Sales Analytics | 1 | 7 | 4 | 2 |
| Revenue Management | 1 | 7 | 5 | 3 |
| Customer Management | 1 | 1 | 0 | 1 |
| Product Management | 1 | 1 | 3 | 0 |
| Partner Management | 1 | 1 | 0 | 1 |
| Geography Management | 1 | 1 | 0 | 1 |
| Sales Operations | 1 | 1 | 0 | 0 |
| Contract Management | 1 | 1 | 0 | 1 |
| Time Intelligence | 1 | 1 | 0 | 1 |

---

## Navigation

- [← Back to Index](../index.md)
- [← Back to Semantic Summary](../semantic_summary.md)
- [View All Entities →](../entities/index.md)
- [View All Relationships →](../relationships/index.md)
- [View All Measures →](../measures/index.md)
