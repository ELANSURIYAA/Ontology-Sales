---
title: Renewal
type: glossary
description: Contract renewal transaction representing the extension of an existing customer contract
resource: glossary
tags: [okf, glossary, renewal, contract, transaction, retention]
timestamp: 2026-07-28T00:00:00Z
---

# Renewal

## Business Definition

A Renewal is a contract renewal transaction that represents the extension or continuation of an existing customer contract. It signifies that an existing customer has chosen to continue their relationship and renew their contract for an additional term.

---

## Business Meaning

A Renewal transaction indicates:
- Customer retention and satisfaction
- Continuation of existing customer relationship
- Recurring revenue stream
- Successful customer success and account management
- Predictable revenue base

---

## Technical Mapping

**Source Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: is_renewal  
**Indicator Value**: is_renewal = 1

---

## Synonyms

- Contract Renewal
- Renewal Transaction
- Renewal Booking
- Contract Extension
- Subscription Renewal

---

## Related Concepts

- [Net New Business](./net-new-business.md) - Opposite of renewal (new business)
- [Booking Transaction](./booking-transaction.md) - Parent concept
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Measure of renewal revenue

---

## Characteristics

Renewal transactions typically include:
- Existing customer relationship
- Continuation of previous contract
- May include price adjustments
- May include quantity changes
- May include service level changes
- Represents customer retention

---

## Business Rules

1. Renewal transactions are identified by is_renewal = 1
2. Renewals represent existing customer relationships
3. Renewals contribute to recurring revenue
4. Renewal rate is a key customer success metric
5. Renewals may occur at different pricing than original contract

---

## Types of Renewals

- **Automatic Renewal** - Contract renews automatically per terms
- **Manual Renewal** - Requires explicit customer action
- **Early Renewal** - Renewal before contract expiration
- **On-time Renewal** - Renewal at contract expiration
- **Late Renewal** - Renewal after contract expiration

---

## Usage Context

Renewals are critical for:
- Customer retention measurement
- Recurring revenue tracking
- Customer lifetime value calculation
- Customer success evaluation
- Revenue predictability
- Churn analysis

---

## Related Metrics

- Renewal Rate
- Renewal Revenue
- Customer Retention Rate
- Net Revenue Retention
- Gross Revenue Retention

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Renewal revenue tracking
- [Sales Analytics](../domains/sales-analytics.md) - Renewal transaction analysis
- [Customer Management](../domains/customer-management.md) - Customer retention

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Measure: Renewal Booking Amount USD →](../measures/renewal-booking-amount-usd.md)
- [View Related Concept: Net New Business →](./net-new-business.md)
