---
title: Revenue Management Domain
type: domain
description: Revenue recognition, contract value management, and financial metrics
resource: domains
tags: [okf, domain, revenue, financial, acv, tcv]
timestamp: 2026-07-28T00:00:00Z
---

# Revenue Management Domain

## Business Description

The Revenue Management domain focuses on revenue recognition, contract value management, and financial performance metrics. It provides analytical capabilities for tracking annual contract value (ACV), total contract value (TCV), and distinguishing between renewal and net new business revenue streams.

---

## Business Purpose

This domain enables organizations to:

- Track and analyze annual and total contract values
- Distinguish between renewal and net new business revenue
- Monitor revenue composition and trends
- Support financial planning and forecasting
- Measure revenue performance across business dimensions
- Analyze contract value realization

---

## Related Entities

### Primary Entity
- [Booking Transaction](../entities/booking-transaction.md) - Source of all revenue metrics including booking amount, ACV, and TCV

### Supporting Entities
- [Customer](../entities/customer.md) - Revenue by customer segment and account tier
- [Product](../entities/product.md) - Revenue by product family and offer type
- [Contract](../entities/contract.md) - Contract terms affecting revenue recognition
- [Date](../entities/date.md) - Time-based revenue analysis

---

## Related Measures

### Contract Value Metrics
- [Total ACV USD](../measures/total-acv-usd.md) - Total annual contract value in US dollars
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value in US dollars

### Revenue Metrics
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Total booked sales amount
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Revenue from renewal transactions
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - Revenue from new business transactions

### Supporting Metrics
- [Booking Count](../measures/booking-count.md) - Transaction volume
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average transaction size

---

## Related Relationships

- [Bookings to Customers](../relationships/bookings-to-customers.md) - Revenue by customer
- [Bookings to Products](../relationships/bookings-to-products.md) - Revenue by product
- [Bookings to Contracts](../relationships/bookings-to-contracts.md) - Revenue by contract type
- [Bookings to Dates](../relationships/bookings-to-dates.md) - Revenue over time
- [Bookings to Geographies](../relationships/bookings-to-geographies.md) - Revenue by geography
- [Bookings to Partners](../relationships/bookings-to-partners.md) - Revenue by channel
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) - Revenue by sales rep

---

## Key Business Concepts

- [ACV](../glossary/acv.md) - Annual Contract Value
- [TCV](../glossary/tcv.md) - Total Contract Value
- [Booking Transaction](../glossary/booking-transaction.md) - Revenue-generating event
- [Renewal](../glossary/renewal.md) - Renewal revenue stream
- [Net New Business](../glossary/net-new-business.md) - New business revenue stream

---

## Analytical Use Cases

1. **Contract Value Analysis** - Track ACV and TCV trends and composition
2. **Revenue Mix Analysis** - Analyze proportion of renewal vs net new revenue
3. **Revenue Forecasting** - Project future revenue based on booking patterns
4. **Customer Revenue Analysis** - Measure revenue by customer segment and tier
5. **Product Revenue Analysis** - Evaluate product family and offer type revenue performance
6. **Time-based Revenue Analysis** - Track revenue trends across fiscal periods
7. **Channel Revenue Analysis** - Assess revenue contribution by partner and route-to-market

---

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.fact_bookings  
**Key Fields**: booking_amount_usd, acv_usd, tcv_usd, is_renewal  
**Grain**: Individual booking transaction  
**Currency**: USD

---

## Business Rules

1. **ACV Calculation**: Annual contract value represents the annualized revenue from a booking
2. **TCV Calculation**: Total contract value represents the full contract term revenue
3. **Renewal Classification**: Bookings are classified as renewal when is_renewal = 1
4. **Net New Classification**: Bookings are classified as net new when is_renewal = 0
5. **Currency Standard**: All revenue metrics are expressed in US dollars
6. **Revenue Recognition**: Booking amount represents recognized revenue at booking time

---

## Financial Metrics Relationships

```
Total Booking Amount USD
├── Renewal Booking Amount USD (is_renewal = 1)
└── Net New Booking Amount USD (is_renewal = 0)

Contract Values
├── Total ACV USD (annualized value)
└── Total TCV USD (full term value)
```

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Source of booking transaction data

### Related Domains
- [Customer Management](./customer-management.md) - Revenue by customer attributes
- [Product Management](./product-management.md) - Revenue by product attributes
- [Contract Management](./contract-management.md) - Contract terms affecting revenue
- [Time Intelligence](./time-intelligence.md) - Time-based revenue analysis
- [Partner Management](./partner-management.md) - Channel revenue analysis
- [Geography Management](./geography-management.md) - Geographic revenue analysis
- [Sales Operations](./sales-operations.md) - Sales rep revenue performance

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Related Entities →](../entities/index.md)
- [View Related Measures →](../measures/index.md)
- [View Glossary →](../glossary/index.md)
