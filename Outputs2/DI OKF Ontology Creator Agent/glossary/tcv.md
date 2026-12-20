---
title: TCV
type: glossary
description: Total Contract Value representing the complete value of a contract over its full term
resource: glossary
tags: [okf, glossary, tcv, financial, contract-value]
timestamp: 2026-07-28T00:00:00Z
---

# TCV

## Business Definition

TCV (Total Contract Value) represents the total value of a contract over its full term in US dollars. It captures the complete revenue commitment from a contract, including all years and all components, providing visibility into long-term revenue commitments.

TCV is the sum of all revenue expected from a contract over its entire duration, regardless of contract length.

---

## Business Meaning

TCV is a critical financial metric for understanding total contract commitments and long-term revenue pipeline. It enables:

- **Total Commitment Tracking**: Understand complete contract value commitments
- **Multi-Year Deal Visibility**: Track value of multi-year contracts
- **Revenue Pipeline**: Monitor future revenue commitments
- **Deal Size Analysis**: Evaluate total deal values independent of term
- **Contract Portfolio**: Assess total value of contract portfolio

---

## Technical Mapping

**Source Field**: bookings.tcv_usd

**Source Table**: quotetobooking.fact_bookings

**Data Type**: Numeric (Currency)

**Unit**: US Dollars (USD)

---

## Synonyms

- Total Contract Value
- Total Deal Value
- Contract Lifetime Value
- Full Contract Value

---

## Related Concepts

- [ACV](acv.md) — Annual Contract Value (annualized portion of TCV)
- [Booking Transaction](booking-transaction.md) — Transaction containing TCV
- [Renewal](renewal.md) — Renewal transactions contribute to TCV
- [Net New Business](net-new-business.md) — Net new transactions contribute to TCV
- Contract Commitment — Total value commitment over contract term
- Multi-Year Deal — Contract spanning multiple years with significant TCV

---

## Related Entities

- [Bookings](../entities/bookings.md) — Entity containing TCV field
- [Contracts](../entities/contracts.md) — Contract terms define TCV period

---

## Related Measures

- [Total TCV USD](../measures/total-tcv-usd.md) — Aggregate TCV across all bookings
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount
- [Total ACV USD](../measures/total-acv-usd.md) — Total annual contract value

---

## Usage Examples

### TCV Calculation Example

For a 3-year contract with annual value of $100,000:
- **Annual Value**: $100,000
- **Contract Term**: 3 years
- **TCV**: $100,000 × 3 = $300,000

### TCV vs. ACV Comparison

| Contract | Term | Annual Value | ACV | TCV |
|----------|------|--------------|-----|-----|
| Contract A | 1 year | $100,000 | $100,000 | $100,000 |
| Contract B | 3 years | $100,000 | $100,000 | $300,000 |
| Contract C | 5 years | $100,000 | $100,000 | $500,000 |

All three contracts have the same ACV ($100,000) but different TCVs based on contract term length.

---

## Business Rules

1. **Positive Value**: TCV must be non-negative
2. **Currency**: TCV is expressed in US dollars (USD)
3. **Full Term**: TCV represents the complete value over the entire contract term
4. **Consistency**: TCV should be consistent with ACV and contract term (TCV ≈ ACV × term years)
5. **Multi-Year Focus**: TCV is particularly important for multi-year contracts

---

## Analytical Applications

### Contract Commitment Analysis

- Track total TCV trends over time
- Monitor TCV growth rates
- Compare TCV across customer segments

### Multi-Year Deal Analysis

- Identify large multi-year deals by TCV
- Track multi-year contract trends
- Evaluate contract term preferences

### Customer Value Analysis

- Calculate total TCV per customer
- Identify highest-value customers by TCV
- Track customer commitment levels

### Deal Size Analysis

- Compare total deal sizes by TCV
- Evaluate deal size trends over time
- Analyze TCV by product and segment

---

## Relationship to ACV

TCV and ACV are related but distinct metrics:

**TCV = ACV × Contract Term (in years)**

- **TCV** shows total commitment over full contract term
- **ACV** shows annualized value for consistent comparison
- Both metrics are essential for comprehensive contract analysis

### When to Use TCV vs. ACV

**Use TCV when:**
- Analyzing total deal sizes
- Tracking long-term revenue commitments
- Evaluating multi-year contract values
- Assessing total contract portfolio value

**Use ACV when:**
- Comparing contracts with different terms
- Tracking recurring revenue trends
- Evaluating subscription performance
- Normalizing revenue across time periods

---

## Semantic Links

- [Glossary Index](index.md)
- [ACV Glossary](acv.md)
- [Bookings Entity](../entities/bookings.md)
- [Total TCV USD Measure](../measures/total-tcv-usd.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: TCV
- **Full Name**: Total Contract Value
- **Category**: Financial Concept
- **Source Field**: bookings.tcv_usd
- **Unit**: USD
- **Related Standard**: SaaS metrics, contract management metrics
