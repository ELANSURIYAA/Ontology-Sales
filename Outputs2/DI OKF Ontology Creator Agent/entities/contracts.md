---
title: Contracts
type: entity
description: Dimension entity describing commercial agreements and service coverage terms
resource: entities
tags: [okf, entity, dimension, contracts, agreements]
timestamp: 2026-07-28T00:00:00Z
---

# Contracts

## Business Definition

The Contracts entity describes the commercial agreement or service coverage terms associated with a booking, including contract type, duration, renewal behavior, and support coverage level. This dimension enables analysis of booking transactions by contract characteristics, terms, and service levels.

Each contract record represents a unique commercial agreement type with associated business attributes used for contract management, renewal tracking, and service level analysis.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_contract

**Source Columns**:
- contract_key
- contract_type
- term_months
- auto_renew_flag
- coverage_level

---

## Attributes

### Surrogate Key

- **contract_key** — Surrogate key that uniquely identifies a contract record in the contract dimension

### Contract Type Attributes

- **contract_type** — Type of commercial agreement or support entitlement, such as Enterprise Agreement, SaaS Subscription, or Solution Support

### Term Attributes

- **term_months** — Number of months covered by the contract or subscription term

### Renewal Attributes

- **auto_renew_flag** — Indicator showing whether the contract is set to renew automatically at the end of its term

### Service Level Attributes

- **coverage_level** — Service or support coverage level provided under the contract

---

## Primary Keys

- **contract_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Contracts](../relationships/bookings-to-contracts.md) — Many bookings can be associated with one contract

---

## Measures

All booking-related measures can be analyzed by contract attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by contract type
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by contract type
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by contract type
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by contract type
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Renewal revenue by contract type
- [Average Booking Value USD](../measures/average-booking-value-usd.md) — Average booking value by contract type

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with contracts
- [Renewal](../glossary/renewal.md) — Contract renewal transactions
- [ACV](../glossary/acv.md) — Annual Contract Value
- [TCV](../glossary/tcv.md) — Total Contract Value
- Contract Term — Duration of commercial agreement
- Service Level Agreement — Service and support commitments

---

## Business Rules

1. **Unique Contract Key**: Each contract record must have a unique contract_key
2. **Contract Type**: contract_type should contain valid commercial agreement classifications
3. **Term Months**: term_months should be a positive integer representing the contract duration
4. **Auto Renew Flag**: auto_renew_flag should be a boolean indicator (0 or 1)
5. **Coverage Level**: coverage_level should represent valid service or support levels
6. **Term Consistency**: term_months should be consistent with contract_type (e.g., annual contracts should have term_months = 12)

---

## Usage Guidelines

### Contract Type Analysis

Analyze booking performance by contract type:
- Compare booking amounts across Enterprise Agreements, SaaS Subscriptions, and Solution Support
- Track contract type trends over time
- Evaluate contract type preferences by customer segment

### Contract Term Analysis

Evaluate contract term performance:
- Compare booking amounts by contract term length
- Track average contract terms over time
- Analyze term length preferences by customer and product

### Auto Renewal Analysis

Assess auto-renewal adoption:
- Compare booking amounts for auto-renew vs. manual renewal contracts
- Track auto-renewal adoption rates
- Evaluate renewal risk by auto-renewal status

### Coverage Level Analysis

Analyze service coverage levels:
- Compare booking amounts by coverage level
- Track coverage level preferences by customer segment
- Evaluate upsell opportunities to higher coverage levels

### Contract Portfolio Management

Support contract portfolio optimization:
- Analyze contract mix and balance
- Identify contract standardization opportunities
- Evaluate contract profitability by type and term

---

## Analytical Use Cases

1. **Contract Type Performance** — Compare booking performance across contract types
2. **Term Length Analysis** — Analyze booking amounts and customer preferences by contract term
3. **Auto Renewal Adoption** — Track adoption of auto-renewal contracts
4. **Coverage Level Trends** — Monitor service coverage level preferences and trends
5. **Renewal Risk Management** — Identify contracts at risk based on auto-renewal status
6. **Contract Standardization** — Identify opportunities to standardize contract types
7. **Upsell Analysis** — Identify coverage level upsell opportunities
8. **Contract Profitability** — Evaluate profitability by contract type and term
9. **Customer Lifetime Value** — Calculate lifetime value based on contract terms and renewal behavior
10. **Contract Compliance** — Monitor contract terms and coverage commitments

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Contracts Relationship](../relationships/bookings-to-contracts.md)
- [Renewal Glossary](../glossary/renewal.md)
- [ACV Glossary](../glossary/acv.md)
- [TCV Glossary](../glossary/tcv.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: contracts
- **Entity Type**: Dimension
- **Primary Key**: contract_key
- **Attribute Count**: 5
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_contract
- **Related Fact**: bookings
