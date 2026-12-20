---
title: TCV
type: glossary
description: Total Contract Value - Total revenue value of a contract over its full term
resource: glossary
tags: [okf, glossary, tcv, contract, revenue, financial]
timestamp: 2026-07-28T00:00:00Z
---

# TCV

## Business Definition

TCV (Total Contract Value) represents the total revenue value of a contract over its full term. It captures the complete financial commitment of a contract regardless of its duration, providing a view of total contract worth.

---

## Business Meaning

TCV is a key financial metric used to:
- Measure total contract commitment value
- Track total revenue potential from contracts
- Assess overall contract portfolio value
- Support long-term revenue planning
- Evaluate total deal sizes and contract values

---

## Technical Mapping

**Source Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: tcv_usd  
**Data Type**: Decimal  
**Currency**: USD

---

## Synonyms

- Total Contract Value
- Total Deal Value
- Contract Lifetime Value
- Full Contract Value

---

## Related Concepts

- [ACV](./acv.md) - Annual Contract Value (annualized portion of TCV)
- [Booking Transaction](./booking-transaction.md) - Source of TCV data
- [Total TCV USD](../measures/total-tcv-usd.md) - Measure using TCV

---

## Calculation

**Formula**: ACV × Contract Term in Years

**Example**:
- 3-year contract with $100,000 ACV
- TCV = $100,000 × 3 = $300,000

---

## Business Rules

1. TCV represents total value over the complete contract term
2. For one-year contracts, TCV equals ACV
3. For multi-year contracts, TCV is greater than ACV
4. TCV is semi-additive across time (should not be summed across multiple periods for the same contract)
5. All TCV values are expressed in US dollars

---

## Usage Context

TCV is commonly used in:
- Multi-year contract analysis
- Enterprise agreement evaluation
- Total deal size measurement
- Contract portfolio valuation
- Long-term revenue forecasting

---

## Relationship to ACV

- **TCV** = Total value over full contract term
- **ACV** = Annualized value (TCV ÷ term in years)
- **Example**: 3-year contract with $300K TCV has $100K ACV

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Contract value management
- [Sales Analytics](../domains/sales-analytics.md) - Total contract value measurement

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Measure: Total TCV USD →](../measures/total-tcv-usd.md)
- [View Related Concept: ACV →](./acv.md)
