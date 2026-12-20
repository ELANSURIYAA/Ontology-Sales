---
title: Metrics Overview
type: index
description: Comprehensive catalog of business measures and KPIs for sales bookings and revenue analytics
resource: knowledge_bundle
tags: [okf, metrics, measures, kpi]
timestamp: 2026-07-28T00:00:00Z
---

# Metrics Overview

## Introduction

This document provides a comprehensive catalog of all business measures and key performance indicators (KPIs) available in the sales bookings and revenue analytics semantic model.

---

## Metric Categories

### Volume Metrics

Metrics that measure transaction and unit volumes:

- [Booking Count](measures/booking-count.md) — Count of booking transaction records
- [Distinct Order Count](measures/distinct-order-count.md) — Count of distinct sales orders
- [Total Quantity](measures/total-quantity.md) — Total units, licenses, or services booked

### Revenue Metrics

Metrics that measure financial performance:

- [Total Booking Amount USD](measures/total-booking-amount-usd.md) — Total booked sales amount after pricing and discounts
- [Total ACV USD](measures/total-acv-usd.md) — Total annual contract value
- [Total TCV USD](measures/total-tcv-usd.md) — Total contract value over full contract term
- [Renewal Booking Amount USD](measures/renewal-booking-amount-usd.md) — Total booked sales for renewal transactions
- [Net New Booking Amount USD](measures/net-new-booking-amount-usd.md) — Total booked sales for non-renewal transactions

### Average Metrics

Metrics that measure averages and rates:

- [Average Discount Pct](measures/average-discount-pct.md) — Average discount applied to booked items
- [Average Selling Price USD](measures/average-selling-price-usd.md) — Average booked revenue per unit sold
- [Average Booking Value USD](measures/average-booking-value-usd.md) — Average booking value per transaction

---

## Metric Definitions

### Volume Metrics

#### Booking Count
- **Description**: Count of booking transaction records
- **Formula**: `COUNT(bookings.booking_id)`
- **Use Case**: Track transaction volume and activity levels

#### Distinct Order Count
- **Description**: Count of distinct sales orders associated with booking transactions
- **Formula**: `COUNT(DISTINCT bookings.order_number)`
- **Use Case**: Measure unique order volume independent of line items

#### Total Quantity
- **Description**: Total number of units, licenses, or services booked
- **Formula**: `SUM(bookings.quantity)`
- **Use Case**: Track product and service unit volumes

---

### Revenue Metrics

#### Total Booking Amount USD
- **Description**: Total booked sales amount in US dollars after pricing and discount adjustments
- **Formula**: `SUM(bookings.booking_amount_usd)`
- **Use Case**: Primary revenue metric for booking performance

#### Total ACV USD
- **Description**: Total annual contract value in US dollars
- **Formula**: `SUM(bookings.acv_usd)`
- **Use Case**: Measure annualized recurring revenue

#### Total TCV USD
- **Description**: Total contract value in US dollars
- **Formula**: `SUM(bookings.tcv_usd)`
- **Use Case**: Measure total contract commitment over full term

#### Renewal Booking Amount USD
- **Description**: Total booked sales amount in US dollars for renewal transactions
- **Formula**: `SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)`
- **Use Case**: Track renewal revenue performance

#### Net New Booking Amount USD
- **Description**: Total booked sales amount in US dollars for non-renewal transactions
- **Formula**: `SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)`
- **Use Case**: Track new business acquisition revenue

---

### Average Metrics

#### Average Discount Pct
- **Description**: Average discount applied to booked items or services
- **Formula**: `AVG(bookings.discount_pct)`
- **Use Case**: Monitor pricing and discount strategies

#### Average Selling Price USD
- **Description**: Average booked revenue per unit sold in US dollars
- **Formula**: `SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)`
- **Use Case**: Track effective unit pricing

#### Average Booking Value USD
- **Description**: Average booking value in US dollars per distinct booking transaction
- **Formula**: `SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)`
- **Use Case**: Measure average deal size

---

## Metric Relationships

### Related Entities

All metrics are calculated from the [Bookings](entities/bookings.md) fact entity and can be analyzed across the following dimensions:

- [Customers](entities/customers.md)
- [Products](entities/products.md)
- [Partners](entities/partners.md)
- [Geographies](entities/geographies.md)
- [Sales Representatives](entities/sales-representatives.md)
- [Contracts](entities/contracts.md)
- [Dates](entities/dates.md)

### Related Glossary Terms

- [ACV](glossary/acv.md) — Annual Contract Value
- [TCV](glossary/tcv.md) — Total Contract Value
- [Booking Transaction](glossary/booking-transaction.md) — Individual completed sales booking event
- [Renewal](glossary/renewal.md) — Contract renewal transaction
- [Net New Business](glossary/net-new-business.md) — New customer acquisition transaction

---

## Analytical Applications

### Revenue Analysis
- Compare Total Booking Amount USD across customer segments
- Track ACV and TCV trends over fiscal periods
- Analyze renewal vs. net new revenue mix

### Performance Analysis
- Monitor booking count and order count trends
- Evaluate sales representative performance using booking metrics
- Compare partner channel effectiveness

### Pricing Analysis
- Track Average Discount Pct by product family
- Monitor Average Selling Price USD trends
- Analyze Average Booking Value USD by customer tier

### Volume Analysis
- Track Total Quantity by product and geography
- Monitor booking count by sales team
- Analyze order volumes by partner type

---

## Complete Measure Catalog

| Measure | Category | Aggregation | Related Entity |
|---------|----------|-------------|----------------|
| [Booking Count](measures/booking-count.md) | Volume | COUNT | Bookings |
| [Distinct Order Count](measures/distinct-order-count.md) | Volume | COUNT DISTINCT | Bookings |
| [Total Quantity](measures/total-quantity.md) | Volume | SUM | Bookings |
| [Total Booking Amount USD](measures/total-booking-amount-usd.md) | Revenue | SUM | Bookings |
| [Total ACV USD](measures/total-acv-usd.md) | Revenue | SUM | Bookings |
| [Total TCV USD](measures/total-tcv-usd.md) | Revenue | SUM | Bookings |
| [Renewal Booking Amount USD](measures/renewal-booking-amount-usd.md) | Revenue | SUM | Bookings |
| [Net New Booking Amount USD](measures/net-new-booking-amount-usd.md) | Revenue | SUM | Bookings |
| [Average Discount Pct](measures/average-discount-pct.md) | Average | AVG | Bookings |
| [Average Selling Price USD](measures/average-selling-price-usd.md) | Average | CALCULATED | Bookings |
| [Average Booking Value USD](measures/average-booking-value-usd.md) | Average | CALCULATED | Bookings |

---

## Navigation

- [Back to Index](index.md)
- [Semantic Summary](semantic_summary.md)
- [Measures Index](measures/index.md)
- [Entities Index](entities/index.md)
