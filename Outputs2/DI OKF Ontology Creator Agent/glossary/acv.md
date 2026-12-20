---
title: ACV
type: glossary
description: Annual Contract Value representing the annualized value of a contract or booking
resource: glossary
tags: [okf, glossary, acv, financial, contract-value]
timestamp: 2026-07-28T00:00:00Z
---

# ACV

## Business Definition

ACV (Annual Contract Value) represents the annualized value of a contract or booking in US dollars. It provides a normalized view of contract value independent of contract term length, enabling consistent comparison across contracts with different durations.

ACV is calculated by dividing the total contract value by the number of years in the contract term, providing a standardized annual revenue metric.

---

## Business Meaning

ACV is a critical financial metric for understanding recurring revenue and subscription business performance. It enables:

- **Revenue Normalization**: Compare contracts with different terms on an annual basis
- **Recurring Revenue Tracking**: Monitor annualized recurring revenue trends
- **Subscription Performance**: Evaluate subscription and recurring business health
- **Customer Value**: Assess annual customer value independent of contract length
- **Growth Measurement**: Track annual revenue growth and expansion

---

## Technical Mapping

**Source Field**: bookings.acv_usd

**Source Table**: quotetobooking.fact_bookings

**Data Type**: Numeric (Currency)

**Unit**: US Dollars (USD)

---

## Synonyms

- Annual Contract Value
- Annualized Contract Value
- Annual Recurring Revenue (ARR) — Similar concept, though ARR typically refers to subscription-only revenue
- Annualized Revenue

---

## Related Concepts

- [TCV](tcv.md) — Total Contract Value over full contract term
- [Booking Transaction](booking-transaction.md) — Transaction containing ACV
- [Renewal](renewal.md) — Renewal transactions contribute to ACV
- [Net New Business](net-new-business.md) — Net new transactions contribute to ACV
- Recurring Revenue — Revenue that repeats on regular basis
- Subscription Revenue — Revenue from subscription-based offerings

---

## Related Entities

- [Bookings](../entities/bookings.md) — Entity containing ACV field
- [Contracts](../entities/contracts.md) — Contract terms influence ACV calculation

---

## Related Measures

- [Total ACV USD](../measures/total-acv-usd.md) — Aggregate ACV across all bookings
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount
- [Total TCV USD](../measures/total-tcv-usd.md) — Total contract value

---

## Usage Examples

### ACV Calculation Example

For a 3-year contract with total value of $300,000:
- **TCV**: $300,000
- **Contract Term**: 3 years
- **ACV**: $300,000 / 3 = $100,000 per year

### ACV vs. TCV Comparison

| Contract | Term | TCV | ACV |
|----------|------|-----|-----|
| Contract A | 1 year | $100,000 | $100,000 |
| Contract B | 3 years | $300,000 | $100,000 |
| Contract C | 5 years | $500,000 | $100,000 |

All three contracts have the same ACV ($100,000) despite different TCVs and terms, enabling consistent comparison.

---

## Business Rules

1. **Positive Value**: ACV must be non-negative
2. **Currency**: ACV is expressed in US dollars (USD)
3. **Annualization**: ACV represents the annual value regardless of contract term
4. **Consistency**: ACV should be consistent with TCV and contract term (ACV × term years ≈ TCV)
5. **Subscription Focus**: ACV is most relevant for subscription and recurring revenue contracts

---

## Analytical Applications

### Subscription Business Analysis

- Track total ACV trends over time
- Monitor ACV growth rates
- Compare ACV across customer segments

### Customer Value Analysis

- Calculate average ACV per customer
- Identify high-value customers by ACV
- Track customer ACV expansion and contraction

### Product Performance

- Compare ACV across product families
- Evaluate subscription product performance
- Track ACV by technology domain

### Sales Performance

- Measure sales representative ACV performance
- Track ACV quota attainment
- Evaluate sales team ACV productivity

---

## Semantic Links

- [Glossary Index](index.md)
- [TCV Glossary](tcv.md)
- [Bookings Entity](../entities/bookings.md)
- [Total ACV USD Measure](../measures/total-acv-usd.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: ACV
- **Full Name**: Annual Contract Value
- **Category**: Financial Concept
- **Source Field**: bookings.acv_usd
- **Unit**: USD
- **Related Standard**: SaaS metrics, subscription business metrics
