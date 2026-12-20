---
title: ACV
type: glossary
description: Annual Contract Value - Annualized revenue value of a contract
resource: glossary
tags: [okf, glossary, acv, contract, revenue, financial]
timestamp: 2026-07-28T00:00:00Z
---

# ACV

## Business Definition

ACV (Annual Contract Value) represents the annualized revenue value of a contract. It normalizes contract revenue to an annual basis regardless of the actual contract term length, enabling consistent comparison of contracts with different durations.

---

## Business Meaning

ACV is a key financial metric used to:
- Normalize contract values for comparison across different term lengths
- Measure annual recurring revenue potential
- Track annualized revenue trends
- Support revenue forecasting and planning
- Evaluate contract performance on a consistent basis

---

## Technical Mapping

**Source Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: acv_usd  
**Data Type**: Decimal  
**Currency**: USD

---

## Synonyms

- Annual Contract Value
- Annualized Contract Value
- Annual Recurring Revenue (ARR) - when applied to subscription contracts
- Annualized Revenue

---

## Related Concepts

- [TCV](./tcv.md) - Total Contract Value over full term
- [Booking Transaction](./booking-transaction.md) - Source of ACV data
- [Total ACV USD](../measures/total-acv-usd.md) - Measure using ACV

---

## Calculation

**Formula**: TCV ÷ Contract Term in Years

**Example**:
- 3-year contract with $300,000 TCV
- ACV = $300,000 ÷ 3 = $100,000

---

## Business Rules

1. ACV represents annualized value regardless of actual contract term
2. For contracts less than one year, ACV may exceed TCV
3. For multi-year contracts, ACV is less than TCV
4. ACV is semi-additive across time (should not be summed across multiple periods for the same contract)
5. All ACV values are expressed in US dollars

---

## Usage Context

ACV is commonly used in:
- SaaS and subscription business models
- Enterprise software licensing
- Multi-year service contracts
- Recurring revenue analysis
- Contract value normalization

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - Contract value management
- [Sales Analytics](../domains/sales-analytics.md) - Annualized revenue measurement

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Measure: Total ACV USD →](../measures/total-acv-usd.md)
- [View Related Concept: TCV →](./tcv.md)
