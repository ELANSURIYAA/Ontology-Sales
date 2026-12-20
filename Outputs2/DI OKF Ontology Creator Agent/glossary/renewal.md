---
title: Renewal
type: glossary
description: Booking transaction representing the renewal of an existing contract or subscription
resource: glossary
tags: [okf, glossary, renewal, transaction, retention]
timestamp: 2026-07-28T00:00:00Z
---

# Renewal

## Business Definition

A Renewal is a booking transaction representing the renewal of an existing contract or subscription, indicating customer retention and continued business. Renewal transactions occur when a customer chooses to continue their relationship by renewing their contract, subscription, or service agreement.

Renewals are critical indicators of customer satisfaction, product value, and business sustainability.

---

## Business Meaning

Renewal transactions represent:

- **Customer Retention**: Customers choosing to continue their relationship
- **Recurring Revenue**: Predictable, recurring revenue from existing customers
- **Customer Satisfaction**: Indication of customer satisfaction and product value
- **Business Sustainability**: Foundation of sustainable, recurring business
- **Relationship Continuity**: Ongoing customer relationships and commitments

---

## Technical Mapping

**Source Field**: bookings.is_renewal

**Source Table**: quotetobooking.fact_bookings

**Data Type**: Boolean/Integer (0 or 1)

**Value**: 1 indicates renewal transaction, 0 indicates non-renewal (net new)

---

## Synonyms

- Contract Renewal
- Subscription Renewal
- Renewal Transaction
- Renewal Booking
- Renewal Event
- Customer Retention Transaction

---

## Related Concepts

- [Net New Business](net-new-business.md) — Opposite of renewal; new customer acquisition
- [Booking Transaction](booking-transaction.md) — Parent concept; renewal is a type of booking
- [ACV](acv.md) — Annual contract value associated with renewal
- [TCV](tcv.md) — Total contract value associated with renewal
- Customer Retention — Ability to retain existing customers
- Churn — Opposite of renewal; customer loss
- Renewal Rate — Percentage of customers who renew

---

## Related Entities

- [Bookings](../entities/bookings.md) — Entity containing renewal indicator
- [Customers](../entities/customers.md) — Customers who renew
- [Contracts](../entities/contracts.md) — Contracts being renewed
- [Products](../entities/products.md) — Products being renewed

---

## Related Measures

- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Total revenue from renewals
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Total revenue from net new
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total revenue including renewals
- [Booking Count](../measures/booking-count.md) — Count of bookings including renewals

---

## Renewal Types

### Contract Renewal

Renewal of a term-based contract:
- Enterprise agreements
- Multi-year contracts
- Service contracts

### Subscription Renewal

Renewal of a subscription-based service:
- SaaS subscriptions
- Software subscriptions
- Support subscriptions

### Service Renewal

Renewal of ongoing services:
- Maintenance and support
- Professional services
- Managed services

---

## Renewal Characteristics

### Auto-Renewal

Contracts set to renew automatically:
- Reduces renewal friction
- Improves retention rates
- Requires proactive cancellation

### Manual Renewal

Contracts requiring explicit renewal action:
- Requires customer decision
- Provides renewal negotiation opportunity
- Higher risk of non-renewal

---

## Business Rules

1. **Renewal Indicator**: is_renewal field must be set to 1 for renewal transactions
2. **Existing Customer**: Renewals must be associated with existing customers
3. **Prior Contract**: Renewals imply a prior contract or subscription
4. **Mutually Exclusive**: A booking is either a renewal or net new, not both
5. **Retention Metric**: Renewals contribute to customer retention metrics

---

## Analytical Applications

### Renewal Revenue Tracking

- Track total renewal booking amounts
- Monitor renewal revenue trends
- Compare renewal vs. net new revenue

### Renewal Rate Analysis

- Calculate renewal rates by customer segment
- Track renewal rates over time
- Identify renewal risk factors

### Customer Retention Analysis

- Measure customer retention through renewals
- Identify high-retention customer segments
- Analyze factors driving retention

### Churn Analysis

- Identify non-renewal patterns
- Analyze churn risk factors
- Develop churn prevention strategies

---

## Renewal Metrics

### Renewal Rate

Percentage of customers or contracts that renew:
```
Renewal Rate = (Renewed Customers / Total Eligible Customers) × 100%
```

### Renewal Revenue Rate

Percentage of revenue that renews:
```
Renewal Revenue Rate = (Renewal Booking Amount / Total Eligible Revenue) × 100%
```

### Net Revenue Retention

Revenue retention including expansion:
```
Net Revenue Retention = ((Renewal Revenue + Expansion Revenue - Contraction Revenue) / Prior Period Revenue) × 100%
```

---

## Renewal vs. Net New Comparison

| Aspect | Renewal | Net New |
|--------|---------|---------|
| Customer | Existing | New or expanding |
| Risk | Lower (proven value) | Higher (unproven) |
| Sales Cycle | Shorter | Longer |
| Cost of Sale | Lower | Higher |
| Predictability | Higher | Lower |
| Growth Type | Retention | Acquisition/Expansion |

---

## Semantic Links

- [Glossary Index](index.md)
- [Net New Business Glossary](net-new-business.md)
- [Booking Transaction Glossary](booking-transaction.md)
- [Bookings Entity](../entities/bookings.md)
- [Renewal Booking Amount USD Measure](../measures/renewal-booking-amount-usd.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: Renewal
- **Category**: Transaction Concept
- **Source Field**: bookings.is_renewal
- **Value**: 1 (renewal) or 0 (net new)
- **Related Metric**: Renewal Rate, Customer Retention
