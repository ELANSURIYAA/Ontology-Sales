---
title: Sales Analytics Domain
type: domain
description: Core sales booking transaction analysis and performance measurement
resource: domains
tags: [okf, domain, sales, analytics, bookings]
timestamp: 2026-07-28T00:00:00Z
---

# Sales Analytics Domain

## Business Description

The Sales Analytics domain encompasses the core sales booking transaction analysis and performance measurement capabilities. It provides the foundational fact data for analyzing completed sales bookings across all business dimensions including customers, products, partners, geographies, sales representatives, contracts, and time periods.

---

## Business Purpose

This domain enables organizations to:

- Track and analyze individual booking transactions
- Measure sales performance across multiple dimensions
- Monitor booking volumes and order patterns
- Analyze booking composition and transaction characteristics
- Support operational and strategic sales decision-making

---

## Related Entities

### Primary Entity
- [Booking Transaction](../entities/booking-transaction.md) - Individual completed sales booking transactions with financial measures, quantities, and dimensional links

### Related Dimension Entities
- [Customer](../entities/customer.md) - Customer organizations placing orders
- [Product](../entities/product.md) - Products and service offerings sold
- [Partner](../entities/partner.md) - Sales channel partners
- [Geography](../entities/geography.md) - Geographic sales territories
- [Sales Representative](../entities/sales-representative.md) - Sales personnel
- [Contract](../entities/contract.md) - Commercial agreements
- [Date](../entities/date.md) - Calendar and fiscal time periods

---

## Related Measures

### Volume Metrics
- [Booking Count](../measures/booking-count.md) - Count of booking transaction records
- [Distinct Order Count](../measures/distinct-order-count.md) - Count of distinct sales orders
- [Total Quantity](../measures/total-quantity.md) - Total units booked

### Revenue Metrics
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Total booked sales amount
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average booking value per transaction

---

## Related Relationships

- [Bookings to Customers](../relationships/bookings-to-customers.md) - Links bookings to customer dimension
- [Bookings to Products](../relationships/bookings-to-products.md) - Links bookings to product dimension
- [Bookings to Partners](../relationships/bookings-to-partners.md) - Links bookings to partner dimension
- [Bookings to Geographies](../relationships/bookings-to-geographies.md) - Links bookings to geography dimension
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) - Links bookings to sales rep dimension
- [Bookings to Contracts](../relationships/bookings-to-contracts.md) - Links bookings to contract dimension
- [Bookings to Dates](../relationships/bookings-to-dates.md) - Links bookings to date dimension

---

## Key Business Concepts

- [Booking Transaction](../glossary/booking-transaction.md) - Completed sales booking event
- [Renewal](../glossary/renewal.md) - Contract renewal transaction
- [Net New Business](../glossary/net-new-business.md) - Non-renewal sales

---

## Analytical Use Cases

1. **Sales Performance Tracking** - Monitor booking volumes and revenue trends over time
2. **Order Analysis** - Analyze order patterns, order sizes, and order composition
3. **Multi-dimensional Analysis** - Slice booking data by customer, product, partner, geography, sales rep, contract, and time
4. **Transaction Analysis** - Examine individual booking transaction characteristics
5. **Comparative Analysis** - Compare performance across different business dimensions

---

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.fact_bookings  
**Grain**: Individual booking transaction  
**Update Frequency**: Daily

---

## Business Rules

1. Each booking transaction must have a unique booking_id
2. Each booking must be associated with valid dimension keys (customer, product, partner, geography, sales rep, contract, date)
3. Booking amounts are recorded in USD
4. Booking transactions represent completed bookings only
5. Each booking is classified as either renewal or net new business

---

## Semantic Links

### Parent Domains
- [Revenue Management](./revenue-management.md) - Uses booking data for revenue metrics

### Related Domains
- [Customer Management](./customer-management.md) - Customer dimension
- [Product Management](./product-management.md) - Product dimension
- [Partner Management](./partner-management.md) - Partner dimension
- [Geography Management](./geography-management.md) - Geography dimension
- [Sales Operations](./sales-operations.md) - Sales representative dimension
- [Contract Management](./contract-management.md) - Contract dimension
- [Time Intelligence](./time-intelligence.md) - Date dimension

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Related Entities →](../entities/index.md)
- [View Related Measures →](../measures/index.md)
