---
title: Net New Business
type: glossary
description: Booking transaction representing new customer acquisition or expansion
resource: glossary
tags: [okf, glossary, net-new, transaction, acquisition, growth]
timestamp: 2026-07-28T00:00:00Z
---

# Net New Business

## Business Definition

Net New Business is a booking transaction representing new customer acquisition or expansion, indicating growth through new business rather than renewals. Net new transactions occur when a customer makes their first purchase or when an existing customer expands their relationship with additional products or services.

Net new business is a critical indicator of business growth, market penetration, and customer acquisition effectiveness.

---

## Business Meaning

Net new business transactions represent:

- **Customer Acquisition**: New customers entering the customer base
- **Business Growth**: Expansion and growth beyond existing customer base
- **Market Penetration**: Success in acquiring new market share
- **Customer Expansion**: Existing customers expanding their purchases
- **Revenue Growth**: New revenue streams from acquisition and expansion

---

## Technical Mapping

**Source Field**: bookings.is_renewal

**Source Table**: quotetobooking.fact_bookings

**Data Type**: Boolean/Integer (0 or 1)

**Value**: 0 indicates net new business transaction, 1 indicates renewal

---

## Synonyms

- Net New
- New Business
- New Customer Acquisition
- Net New Booking
- Net New Transaction
- New Logo (for first-time customers)
- Expansion (for existing customer expansion)

---

## Related Concepts

- [Renewal](renewal.md) — Opposite of net new; customer retention transaction
- [Booking Transaction](booking-transaction.md) — Parent concept; net new is a type of booking
- [ACV](acv.md) — Annual contract value associated with net new business
- [TCV](tcv.md) — Total contract value associated with net new business
- Customer Acquisition — Process of acquiring new customers
- Customer Expansion — Process of expanding existing customer relationships
- New Logo — First-time customer acquisition

---

## Related Entities

- [Bookings](../entities/bookings.md) — Entity containing renewal indicator (is_renewal = 0 for net new)
- [Customers](../entities/customers.md) — New or expanding customers
- [Products](../entities/products.md) — Products sold to new or expanding customers
- [Sales Representatives](../entities/sales-representatives.md) — Sales reps acquiring new business

---

## Related Measures

- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Total revenue from net new business
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Total revenue from renewals
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total revenue including net new
- [Booking Count](../measures/booking-count.md) — Count of bookings including net new

---

## Net New Business Types

### New Customer Acquisition

First-time purchase by a new customer:
- New customer enters the customer base
- First revenue from the customer
- Often called "new logo"
- Highest acquisition cost

### Existing Customer Expansion

Additional purchase by existing customer:
- Customer expands their relationship
- Additional products or services
- Cross-sell or upsell
- Lower acquisition cost than new customer

### New Product Adoption

Existing customer adopts new product:
- Customer purchases different product
- Expands product portfolio
- Cross-sell opportunity
- Indicates product-market fit

---

## Business Rules

1. **Net New Indicator**: is_renewal field must be set to 0 for net new transactions
2. **Growth Transaction**: Net new transactions represent growth beyond renewals
3. **Mutually Exclusive**: A booking is either net new or renewal, not both
4. **Acquisition Metric**: Net new transactions contribute to customer acquisition metrics
5. **Growth Metric**: Net new revenue contributes to growth metrics

---

## Analytical Applications

### New Business Revenue Tracking

- Track total net new booking amounts
- Monitor net new revenue trends
- Compare net new vs. renewal revenue

### Customer Acquisition Analysis

- Measure customer acquisition effectiveness
- Track new customer acquisition rates
- Analyze acquisition costs and ROI

### Growth Analysis

- Measure business growth through net new revenue
- Track growth rates over time
- Identify growth drivers and opportunities

### Revenue Mix Analysis

- Compare net new vs. renewal revenue mix
- Track revenue composition trends
- Evaluate balance between growth and retention

---

## Net New Metrics

### New Customer Acquisition Rate

Rate of new customer acquisition:
```
New Customer Acquisition Rate = New Customers / Total Customers
```

### Net New Revenue Growth

Growth in net new revenue:
```
Net New Revenue Growth = ((Current Period Net New - Prior Period Net New) / Prior Period Net New) × 100%
```

### Customer Acquisition Cost (CAC)

Cost to acquire new customer:
```
CAC = Total Sales and Marketing Costs / Number of New Customers Acquired
```

---

## Net New vs. Renewal Comparison

| Aspect | Net New | Renewal |
|--------|---------|---------|
| Customer | New or expanding | Existing |
| Risk | Higher (unproven) | Lower (proven value) |
| Sales Cycle | Longer | Shorter |
| Cost of Sale | Higher | Lower |
| Predictability | Lower | Higher |
| Growth Type | Acquisition/Expansion | Retention |
| Revenue Type | Growth revenue | Recurring revenue |

---

## Strategic Importance

### Growth Engine

Net new business drives:
- Customer base expansion
- Market share growth
- Revenue growth
- Business scaling

### Balance with Renewals

Healthy business requires balance:
- **Too much net new**: May indicate retention problems
- **Too little net new**: May indicate growth stagnation
- **Optimal mix**: Depends on business model and growth stage

### Investment Considerations

Net new business requires investment in:
- Sales and marketing
- Customer acquisition programs
- Market development
- Product innovation

---

## Semantic Links

- [Glossary Index](index.md)
- [Renewal Glossary](renewal.md)
- [Booking Transaction Glossary](booking-transaction.md)
- [Bookings Entity](../entities/bookings.md)
- [Net New Booking Amount USD Measure](../measures/net-new-booking-amount-usd.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: Net New Business
- **Category**: Transaction Concept
- **Source Field**: bookings.is_renewal
- **Value**: 0 (net new) or 1 (renewal)
- **Related Metric**: Customer Acquisition Rate, Growth Rate
