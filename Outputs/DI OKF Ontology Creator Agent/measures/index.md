---
title: Measures Index
type: index
description: Index of all business measures in the sales bookings and revenue analytics semantic model
resource: measures
tags: [okf, measures, metrics, index]
timestamp: 2026-07-28T00:00:00Z
---

# Measures Index

## Overview

This index catalogs all business measures defined in the sales bookings and revenue analytics semantic model. Measures are organized by category and provide standardized calculations for analytical reporting.

---

## Volume Measures

### [Booking Count](./booking-count.md)
**Description**: Count of booking transaction records  
**Expression**: `COUNT(bookings.booking_id)`

### [Distinct Order Count](./distinct-order-count.md)
**Description**: Count of distinct sales orders  
**Expression**: `COUNT(DISTINCT bookings.order_number)`

### [Total Quantity](./total-quantity.md)
**Description**: Total number of units, licenses, or services booked  
**Expression**: `SUM(bookings.quantity)`

---

## Revenue Measures

### [Total Booking Amount USD](./total-booking-amount-usd.md)
**Description**: Total booked sales amount in US dollars  
**Expression**: `SUM(bookings.booking_amount_usd)`

### [Total ACV USD](./total-acv-usd.md)
**Description**: Total annual contract value in US dollars  
**Expression**: `SUM(bookings.acv_usd)`

### [Total TCV USD](./total-tcv-usd.md)
**Description**: Total contract value in US dollars  
**Expression**: `SUM(bookings.tcv_usd)`

---

## Pricing Measures

### [Average Discount Pct](./average-discount-pct.md)
**Description**: Average discount percentage  
**Expression**: `AVG(bookings.discount_pct)`

### [Average Selling Price USD](./average-selling-price-usd.md)
**Description**: Average booked revenue per unit sold  
**Expression**: `SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)`

### [Average Booking Value USD](./average-booking-value-usd.md)
**Description**: Average booking value per transaction  
**Expression**: `SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)`

---

## Business Type Measures

### [Renewal Booking Amount USD](./renewal-booking-amount-usd.md)
**Description**: Total booked sales amount for renewal transactions  
**Expression**: `SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)`

### [Net New Booking Amount USD](./net-new-booking-amount-usd.md)
**Description**: Total booked sales amount for non-renewal transactions  
**Expression**: `SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)`

---

## Measure Summary

| Measure | Category | Type | Currency |
|---------|----------|------|----------|
| Booking Count | Volume | Count | - |
| Distinct Order Count | Volume | Distinct Count | - |
| Total Quantity | Volume | Sum | - |
| Total Booking Amount USD | Revenue | Sum | USD |
| Total ACV USD | Revenue | Sum | USD |
| Total TCV USD | Revenue | Sum | USD |
| Average Discount Pct | Pricing | Average | % |
| Average Selling Price USD | Pricing | Calculated | USD |
| Average Booking Value USD | Pricing | Calculated | USD |
| Renewal Booking Amount USD | Business Type | Conditional Sum | USD |
| Net New Booking Amount USD | Business Type | Conditional Sum | USD |

---

## Navigation

- [← Back to Main Index](../index.md)
- [← Back to Metrics Catalog](../metrics.md)
- [View Entities →](../entities/index.md)
- [View Domains →](../domains/index.md)
