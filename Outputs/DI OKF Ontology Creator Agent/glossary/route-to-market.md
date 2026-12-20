---
title: Route to Market
type: glossary
description: Sales channel path through which products or services are sold to customers
resource: glossary
tags: [okf, glossary, route-to-market, channel, distribution, partner]
timestamp: 2026-07-28T00:00:00Z
---

# Route to Market

## Business Definition

Route to Market represents the sales channel path through which products or services are sold to customers. It defines the distribution strategy and channel structure used to reach end customers, including direct sales and various partner channel models.

---

## Business Meaning

Route to Market indicates:
- Distribution channel strategy
- Partner involvement in sales process
- Sales channel structure
- Go-to-market approach
- Channel economics and margins
- Market coverage strategy

---

## Technical Mapping

**Source Entity**: [Partner](../entities/partner.md)  
**Source Field**: route_to_market  
**Data Type**: String

---

## Synonyms

- Channel Path
- Distribution Channel
- Go-to-Market Route
- Sales Channel
- Channel Strategy

---

## Related Concepts

- [Partner](../entities/partner.md) - Partner entity containing route to market
- [Partner Management](../domains/partner-management.md) - Domain managing channel strategy

---

## Route to Market Types

### Direct
- **Direct Sales** - Company sells directly to end customer
- **Inside Sales** - Direct sales via phone/online
- **Field Sales** - Direct sales via field representatives

### Indirect (Partner Channels)
- **One-Tier** - Direct reseller to end customer
- **Two-Tier** - Distributor to reseller to end customer
- **OEM** - Original equipment manufacturer partnership
- **Marketplace** - Online marketplace platform
- **Systems Integrator** - SI partner-led sales

---

## Business Rules

1. Route to market defines the channel path for each transaction
2. Different routes may have different pricing and margin structures
3. Partner type and route to market are related but distinct concepts
4. Route to market affects sales cycle and customer relationship
5. Multiple routes to market may exist within a single organization

---

## Channel Structure Examples

**Two-Tier Distribution**:
```
Vendor → Distributor → Reseller → End Customer
```

**One-Tier Distribution**:
```
Vendor → Reseller → End Customer
```

**Direct**:
```
Vendor → End Customer
```

---

## Usage Context

Route to Market is used for:
- Channel strategy planning
- Partner program design
- Pricing and margin management
- Market coverage analysis
- Channel conflict management
- Revenue attribution

---

## Impact on Business

Different routes to market affect:
- **Pricing** - Channel margins and discounts
- **Speed** - Sales cycle length
- **Control** - Customer relationship ownership
- **Cost** - Cost of sales and distribution
- **Reach** - Market coverage and penetration

---

## Related Domains

- [Partner Management](../domains/partner-management.md) - Channel partner and route-to-market management
- [Sales Analytics](../domains/sales-analytics.md) - Channel performance analysis
- [Revenue Management](../domains/revenue-management.md) - Revenue by channel

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Entity: Partner →](../entities/partner.md)
- [View Related Domain: Partner Management →](../domains/partner-management.md)
