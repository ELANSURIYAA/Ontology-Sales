---
title: Net New Business
type: glossary
description: Non-renewal sales transactions representing new customer acquisition or expansion
resource: glossary
tags: [okf, glossary, net-new, new-business, growth, acquisition]
timestamp: 2026-07-28T00:00:00Z
---

# Net New Business

## Business Definition

Net New Business represents non-renewal sales transactions, including new customer acquisitions and expansion business from existing customers. It signifies growth through new customer relationships or increased business from existing customers beyond renewals.

---

## Business Meaning

Net New Business indicates:
- New customer acquisition
- Business growth and expansion
- Market penetration
- New revenue streams
- Sales team effectiveness in winning new business
- Company growth trajectory

---

## Technical Mapping

**Source Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Field**: is_renewal  
**Indicator Value**: is_renewal = 0

---

## Synonyms

- New Business
- Net New
- New Customer Business
- Non-Renewal Business
- New Logo (when referring to new customers)
- Expansion Business (when referring to existing customer expansion)

---

## Related Concepts

- [Renewal](./renewal.md) - Opposite of net new business (renewal transactions)
- [Booking Transaction](./booking-transaction.md) - Parent concept
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - Measure of net new revenue

---

## Characteristics

Net New Business transactions typically include:
- New customer relationships (new logos)
- Additional products to existing customers (upsell)
- Expansion into new use cases (cross-sell)
- New business units within existing customers
- Represents business growth

---

## Business Rules

1. Net new business transactions are identified by is_renewal = 0
2. Includes both new customers and expansion business
3. Represents growth beyond existing contract base
4. Key indicator of sales effectiveness
5. May have different pricing dynamics than renewals

---

## Types of Net New Business

- **New Customer** - First purchase by a new customer organization
- **Upsell** - Additional quantity or higher tier from existing customer
- **Cross-sell** - Different product or service to existing customer
- **Expansion** - New business unit or use case within existing customer
- **Win-back** - Re-acquisition of previously churned customer

---

## Usage Context

Net New Business is critical for:
- Growth measurement
- Sales performance evaluation
- Market expansion tracking
- Customer acquisition cost analysis
- Revenue growth analysis
- Sales capacity planning

---

## Related Metrics

- New Customer Acquisition Rate
- Net New Revenue
- Customer Acquisition Cost (CAC)
- New Logo Count
- Expansion Rate

---

## Related Domains

- [Revenue Management](../domains/revenue-management.md) - New business revenue tracking
- [Sales Analytics](../domains/sales-analytics.md) - New business transaction analysis
- [Customer Management](../domains/customer-management.md) - New customer acquisition

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Measure: Net New Booking Amount USD →](../measures/net-new-booking-amount-usd.md)
- [View Related Concept: Renewal →](./renewal.md)
