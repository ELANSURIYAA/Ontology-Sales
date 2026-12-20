---
title: Metrics Catalog
type: index
description: Complete catalog of business metrics for sales bookings and revenue analytics
resource: knowledge_bundle
tags: [okf, metrics, measures, kpi, analytics]
timestamp: 2026-07-28T00:00:00Z
---

# Metrics Catalog

## Overview

This catalog contains all business metrics defined in the sales bookings and revenue analytics semantic model. Metrics are organized by category and provide standardized calculations for analytical reporting.

---

## Volume Metrics

### [Booking Count](./measures/booking-count.md)
**Description**: Count of booking transaction records  
**Type**: Count  
**Grain**: Booking Transaction  
**Expression**: `COUNT(bookings.booking_id)`

---

### [Distinct Order Count](./measures/distinct-order-count.md)
**Description**: Count of distinct sales orders associated with booking transactions  
**Type**: Distinct Count  
**Grain**: Sales Order  
**Expression**: `COUNT(DISTINCT bookings.order_number)`

---

### [Total Quantity](./measures/total-quantity.md)
**Description**: Total number of units, licenses, or services booked  
**Type**: Sum  
**Grain**: Booking Transaction  
**Expression**: `SUM(bookings.quantity)`

---

## Revenue Metrics

### [Total Booking Amount USD](./measures/total-booking-amount-usd.md)
**Description**: Total booked sales amount in US dollars after pricing and discount adjustments  
**Type**: Sum  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(bookings.booking_amount_usd)`

---

### [Total ACV USD](./measures/total-acv-usd.md)
**Description**: Total annual contract value in US dollars  
**Type**: Sum  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(bookings.acv_usd)`  
**Related Concepts**: [ACV](./glossary/acv.md)

---

### [Total TCV USD](./measures/total-tcv-usd.md)
**Description**: Total contract value in US dollars  
**Type**: Sum  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(bookings.tcv_usd)`  
**Related Concepts**: [TCV](./glossary/tcv.md)

---

## Pricing Metrics

### [Average Discount Pct](./measures/average-discount-pct.md)
**Description**: Average discount applied to booked items or services, stored as a fractional percentage  
**Type**: Average  
**Format**: Percentage  
**Grain**: Booking Transaction  
**Expression**: `AVG(bookings.discount_pct)`

---

### [Average Selling Price USD](./measures/average-selling-price-usd.md)
**Description**: Average booked revenue per unit sold in US dollars  
**Type**: Calculated Average  
**Currency**: USD  
**Grain**: Unit  
**Expression**: `SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)`

---

### [Average Booking Value USD](./measures/average-booking-value-usd.md)
**Description**: Average booking value in US dollars per distinct booking transaction  
**Type**: Calculated Average  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)`

---

## Business Type Metrics

### [Renewal Booking Amount USD](./measures/renewal-booking-amount-usd.md)
**Description**: Total booked sales amount in US dollars for renewal transactions  
**Type**: Conditional Sum  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)`  
**Related Concepts**: [Renewal](./glossary/renewal.md)

---

### [Net New Booking Amount USD](./measures/net-new-booking-amount-usd.md)
**Description**: Total booked sales amount in US dollars for non-renewal transactions  
**Type**: Conditional Sum  
**Currency**: USD  
**Grain**: Booking Transaction  
**Expression**: `SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)`  
**Related Concepts**: [Net New Business](./glossary/net-new-business.md)

---

## Metrics by Category

### Volume Analysis
- [Booking Count](./measures/booking-count.md)
- [Distinct Order Count](./measures/distinct-order-count.md)
- [Total Quantity](./measures/total-quantity.md)

### Revenue Analysis
- [Total Booking Amount USD](./measures/total-booking-amount-usd.md)
- [Total ACV USD](./measures/total-acv-usd.md)
- [Total TCV USD](./measures/total-tcv-usd.md)
- [Renewal Booking Amount USD](./measures/renewal-booking-amount-usd.md)
- [Net New Booking Amount USD](./measures/net-new-booking-amount-usd.md)

### Pricing Analysis
- [Average Discount Pct](./measures/average-discount-pct.md)
- [Average Selling Price USD](./measures/average-selling-price-usd.md)
- [Average Booking Value USD](./measures/average-booking-value-usd.md)

---

## Metrics by Domain

### [Sales Analytics](./domains/sales-analytics.md)
- Booking Count
- Distinct Order Count
- Total Booking Amount USD
- Average Booking Value USD

### [Revenue Management](./domains/revenue-management.md)
- Total Booking Amount USD
- Total ACV USD
- Total TCV USD
- Renewal Booking Amount USD
- Net New Booking Amount USD

### [Product Management](./domains/product-management.md)
- Total Quantity
- Average Selling Price USD
- Average Discount Pct

---

## Usage Guidelines

### Aggregation Rules
- **Additive Metrics**: Can be summed across all dimensions (e.g., Total Booking Amount USD)
- **Semi-Additive Metrics**: Can be summed across some dimensions (e.g., ACV across time)
- **Non-Additive Metrics**: Cannot be summed (e.g., Average Discount Pct)

### Calculation Context
- All metrics are calculated at the booking transaction grain
- Time-based analysis should use the date dimension via date_key
- Currency metrics are expressed in USD
- Percentage metrics are stored as fractional values (0.10 = 10%)

### Related Entities
All metrics are calculated from the [Booking Transaction](./entities/booking-transaction.md) entity and can be sliced by:
- [Customer](./entities/customer.md)
- [Product](./entities/product.md)
- [Partner](./entities/partner.md)
- [Geography](./entities/geography.md)
- [Sales Representative](./entities/sales-representative.md)
- [Contract](./entities/contract.md)
- [Date](./entities/date.md)

---

## Navigation

- [← Back to Index](./index.md)
- [← Back to Semantic Summary](./semantic_summary.md)
- [View All Measures →](./measures/index.md)
- [View Entities →](./entities/index.md)
- [View Glossary →](./glossary/index.md)
