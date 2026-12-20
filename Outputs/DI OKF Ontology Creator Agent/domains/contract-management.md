---
title: Contract Management Domain
type: domain
description: Commercial agreement management, service coverage, and contract terms
resource: domains
tags: [okf, domain, contract, agreement, coverage]
timestamp: 2026-07-28T00:00:00Z
---

# Contract Management Domain

## Business Description

The Contract Management domain encompasses commercial agreement management, service coverage, and contract terms analysis. It describes the commercial agreements and service coverage terms associated with bookings, including contract type, duration, renewal behavior, and support coverage levels.

---

## Business Purpose

This domain enables organizations to:

- Manage and analyze contract types and terms
- Track contract duration and renewal patterns
- Analyze service coverage levels
- Support contract lifecycle management
- Monitor auto-renewal behavior
- Enable contract-based revenue analysis

---

## Related Entities

### Primary Entity
- [Contract](../entities/contract.md) - Commercial agreements and service coverage terms

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Bookings associated with contract terms
- [Customer](../entities/customer.md) - Customer contract relationships

---

## Related Measures

Contract-related analysis uses measures from the Sales Analytics and Revenue Management domains:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by contract type
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by contract type
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by contract type
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal revenue by contract
- [Booking Count](../measures/booking-count.md) - Transaction volume by contract type

---

## Related Relationships

- [Bookings to Contracts](../relationships/bookings-to-contracts.md) - Links booking transactions to contract dimension

---

## Key Business Concepts

- [Coverage Level](../glossary/coverage-level.md) - Service or support coverage level provided under contract

---

## Contract Attributes

### Contract Classification
- **Contract Type** - Type of commercial agreement or support entitlement

### Contract Terms
- **Term Months** - Number of months covered by contract or subscription term
- **Auto Renew Flag** - Indicator for automatic renewal at term end

### Service Coverage
- **Coverage Level** - Service or support coverage level provided

---

## Contract Types

Common contract type classifications:
- Enterprise Agreement
- SaaS Subscription
- Solution Support
- Maintenance Agreement
- Professional Services Agreement

---

## Analytical Use Cases

1. **Contract Type Analysis** - Compare performance across different contract types
2. **Contract Term Analysis** - Analyze contract duration patterns and preferences
3. **Renewal Behavior Analysis** - Track auto-renewal rates and patterns
4. **Coverage Level Analysis** - Evaluate service coverage distribution and revenue
5. **Contract Value Analysis** - Measure ACV and TCV by contract type
6. **Contract Lifecycle Analysis** - Track contract creation, renewal, and expiration
7. **Service Attachment Analysis** - Analyze support and service coverage adoption

---

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_contract  
**Primary Key**: contract_key  
**Type**: Slowly Changing Dimension

---

## Business Rules

1. Each contract must have a unique contract_key (surrogate key)
2. Contract type is required for all contract records
3. Term months indicates the duration of the contract or subscription
4. Auto renew flag indicates whether contract renews automatically
5. Coverage level defines the service or support tier
6. Contract terms affect revenue recognition and renewal patterns

---

## Contract Term Patterns

Common contract term durations:
- 12 months (1 year)
- 24 months (2 years)
- 36 months (3 years)
- 60 months (5 years)

---

## Coverage Levels

Common service coverage levels:
- Basic Support
- Standard Support
- Premium Support
- Enterprise Support
- Mission Critical Support

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Contract dimension for booking analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Contract value and revenue recognition
- [Customer Management](./customer-management.md) - Customer contract relationships
- [Product Management](./product-management.md) - Product-contract associations
- [Time Intelligence](./time-intelligence.md) - Contract term and renewal timing

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Contract Entity →](../entities/contract.md)
- [View Related Relationships →](../relationships/index.md)
