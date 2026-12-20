---
title: Bookings to Contracts
type: relationship
description: Many-to-one relationship connecting booking transactions to contract dimension
resource: relationships
tags: [okf, relationship, bookings, contracts]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Contracts

## Business Description

This relationship connects booking transactions to their associated commercial agreement or service coverage terms. Each booking transaction is associated with one contract type, which defines the commercial terms, duration, renewal behavior, and support coverage level.

This relationship enables analysis of booking performance by contract characteristics, including contract type, term length, auto-renewal status, and coverage level.

---

## Relationship Details

**Relationship Name**: bookings_to_contracts

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Contracts](../entities/contracts.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one contract

---

## Technical Mapping

**Join Condition**:
```
bookings.contract_key = contracts.contract_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_contract

**Join Keys**:
- **Left (Bookings)**: contract_key
- **Right (Contracts)**: contract_key

---

## Business Use Cases

### Contract Type Analysis

Analyze booking performance by contract type:
- Compare booking amounts across Enterprise Agreements, SaaS Subscriptions, and Solution Support
- Track contract type preferences by customer segment
- Evaluate contract type profitability

### Contract Term Analysis

Evaluate booking performance by contract term:
- Compare booking amounts by term length (e.g., 12 months, 24 months, 36 months)
- Track average contract terms over time
- Analyze term length impact on ACV and TCV

### Auto Renewal Analysis

Assess auto-renewal adoption and impact:
- Compare booking amounts for auto-renew vs. manual renewal contracts
- Track auto-renewal adoption rates over time
- Evaluate renewal risk by auto-renewal status

### Coverage Level Analysis

Analyze service coverage level preferences:
- Compare booking amounts by coverage level
- Track coverage level upsell opportunities
- Evaluate coverage level preferences by customer segment

---

## Analytical Queries

### Booking Amount by Contract Type

```sql
SELECT 
    contracts.contract_type,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN contracts ON bookings.contract_key = contracts.contract_key
GROUP BY contracts.contract_type
```

### Average Contract Term

```sql
SELECT 
    AVG(contracts.term_months) AS avg_term_months
FROM bookings
JOIN contracts ON bookings.contract_key = contracts.contract_key
```

### Auto Renewal Adoption Rate

```sql
SELECT 
    contracts.auto_renew_flag,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN contracts ON bookings.contract_key = contracts.contract_key
GROUP BY contracts.auto_renew_flag
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- [Renewal](../glossary/renewal.md) — Contract renewal transaction
- [ACV](../glossary/acv.md) — Annual Contract Value
- [TCV](../glossary/tcv.md) — Total Contract Value

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md)
- [Booking Count](../measures/booking-count.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Contracts Entity](../entities/contracts.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_contracts
- **Source Entity**: bookings
- **Target Entity**: contracts
- **Relationship Type**: many_to_one
- **Join Key**: contract_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_contract
