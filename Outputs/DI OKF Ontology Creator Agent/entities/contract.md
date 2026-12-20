---
title: Contract
type: entity
description: Commercial agreements with type, term, and coverage attributes
resource: entities
tags: [okf, entity, dimension, contract, agreement]
timestamp: 2026-07-28T00:00:00Z
---

# Contract

## Business Definition

The Contract entity describes the commercial agreement or service coverage terms associated with a booking, including contract type, duration, renewal behavior, and support coverage level. It enables contract lifecycle management and contract-based revenue analysis.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_contract  
**Entity Type**: Dimension  
**Primary Key**: contract_key  
**Type**: Slowly Changing Dimension

---

## Attributes

### Identity Attributes
- **contract_key** - Surrogate key that uniquely identifies a contract record in the contract dimension

### Classification Attributes
- **contract_type** - Type of commercial agreement or support entitlement, such as Enterprise Agreement, SaaS Subscription, or Solution Support

### Term Attributes
- **term_months** - Number of months covered by the contract or subscription term
- **auto_renew_flag** - Indicator showing whether the contract is set to renew automatically at the end of its term

### Coverage Attributes
- **coverage_level** - Service or support coverage level provided under the contract

---

## Primary Keys

- **contract_key** - Surrogate key for dimension table

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Contracts](../relationships/bookings-to-contracts.md) - Booking transactions under this contract

---

## Measures

Contract analysis uses measures from the Booking Transaction fact:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by contract type
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by contract type
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by contract type
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal revenue by contract
- [Booking Count](../measures/booking-count.md) - Transaction volume by contract type

---

## Related Concepts

- [Coverage Level](../glossary/coverage-level.md) - Service or support coverage level provided under contract

---

## Business Rules

1. Each contract must have a unique contract_key (surrogate key)
2. Contract type is required for all contract records
3. Term months indicates the duration of the contract or subscription
4. Auto renew flag indicates whether contract renews automatically (1 = yes, 0 = no)
5. Coverage level defines the service or support tier
6. Contract terms affect revenue recognition and renewal patterns
7. Contract records may change over time (slowly changing dimension)

---

## Contract Types

Common contract type classifications:
- **Enterprise Agreement** - Multi-year enterprise-wide agreements
- **SaaS Subscription** - Cloud-based software subscription
- **Solution Support** - Comprehensive solution support contracts
- **Maintenance Agreement** - Product maintenance and updates
- **Professional Services Agreement** - Consulting and implementation services

---

## Contract Term Patterns

Common contract term durations:
- **12 months** - 1 year term
- **24 months** - 2 year term
- **36 months** - 3 year term
- **60 months** - 5 year term

---

## Coverage Levels

Common service coverage levels:
- **Basic Support** - Standard business hours support
- **Standard Support** - Extended hours support
- **Premium Support** - 24x7 support with faster response
- **Enterprise Support** - Dedicated support resources
- **Mission Critical Support** - Highest priority support with guaranteed response times

---

## Data Quality Rules

- contract_key must be unique and not null
- contract_type must not be null
- term_months should be greater than zero
- auto_renew_flag must be 0 or 1
- coverage_level should be a valid coverage tier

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

## Related Domains

- [Contract Management](../domains/contract-management.md) - Primary domain for contract analytics
- [Sales Analytics](../domains/sales-analytics.md) - Contract dimension for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Contract value and revenue recognition

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Contract Management Domain →](../domains/contract-management.md)
- [View Related Relationships →](../relationships/bookings-to-contracts.md)
