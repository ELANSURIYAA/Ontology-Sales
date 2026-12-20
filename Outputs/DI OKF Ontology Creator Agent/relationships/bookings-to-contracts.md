---
title: Bookings to Contracts
type: relationship
description: Links booking transactions to contract dimension for contract-based analysis
resource: relationships
tags: [okf, relationship, bookings, contract]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Contracts

## Relationship Overview

This relationship links booking transactions to the contract dimension, enabling analysis of bookings by contract type, term, coverage level, and renewal behavior.

---

## Source Entity

**Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Dataset**: bookings  
**Source Table**: quotetobooking.fact_bookings  
**Join Column**: contract_key

---

## Target Entity

**Entity**: [Contract](../entities/contract.md)  
**Dataset**: contracts  
**Source Table**: quotetobooking.dim_contract  
**Join Column**: contract_key

---

## Relationship Type

**Cardinality**: Many-to-One  
**Direction**: Booking Transaction → Contract

---

## Business Description

Each booking transaction is associated with a specific contract that defines the commercial agreement terms, including contract type, duration, renewal behavior, and service coverage level. Multiple booking transactions can be associated with the same contract.

---

## Technical Mapping

**Join Condition**:
```sql
bookings.contract_key = contracts.contract_key
```

**Referential Integrity**: Enforced - Each booking must reference a valid contract record

---

## Analytical Use Cases

1. **Contract Type Analysis** - Analyze booking volume and revenue by contract type
2. **Contract Term Analysis** - Evaluate performance by contract duration
3. **Auto-Renewal Analysis** - Track bookings with auto-renewal contracts
4. **Coverage Level Analysis** - Analyze bookings by service coverage level
5. **Contract Value Analysis** - Measure ACV and TCV by contract characteristics

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue by contract
- [Total ACV USD](../measures/total-acv-usd.md) - Annual contract value by contract type
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value by contract type
- [Booking Count](../measures/booking-count.md) - Transaction volume by contract

---

## Related Domains

- [Contract Management](../domains/contract-management.md) - Primary domain for contract analytics
- [Sales Analytics](../domains/sales-analytics.md) - Booking transaction analysis
- [Revenue Management](../domains/revenue-management.md) - Contract value analysis

---

## Navigation

- [← Back to Relationships Index](./index.md)
- [View Source Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Target Entity: Contract →](../entities/contract.md)
