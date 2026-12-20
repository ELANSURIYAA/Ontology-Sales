---
title: Measures Index
type: index
description: Index of all business measures in the sales bookings and revenue analytics knowledge bundle
resource: measures
tags: [okf, measures, metrics, index]
timestamp: 2026-07-28T00:00:00Z
---

# Measures Index

## Overview

This index catalogs all business measures and key performance indicators (KPIs) in the sales bookings and revenue analytics semantic model. All measures are calculated from the [Bookings](../entities/bookings.md) fact entity.

---

## Volume Measures

### [Booking Count](booking-count.md)

Count of booking transaction records.

**Formula**: `COUNT(bookings.booking_id)`

---

### [Distinct Order Count](distinct-order-count.md)

Count of distinct sales orders associated with booking transactions.

**Formula**: `COUNT(DISTINCT bookings.order_number)`

---

### [Total Quantity](total-quantity.md)

Total number of units, licenses, or services booked.

**Formula**: `SUM(bookings.quantity)`

---

## Revenue Measures

### [Total Booking Amount USD](total-booking-amount-usd.md)

Total booked sales amount in US dollars after pricing and discount adjustments.

**Formula**: `SUM(bookings.booking_amount_usd)`

---

### [Total ACV USD](total-acv-usd.md)

Total annual contract value in US dollars.

**Formula**: `SUM(bookings.acv_usd)`

---

### [Total TCV USD](total-tcv-usd.md)

Total contract value in US dollars.

**Formula**: `SUM(bookings.tcv_usd)`

---

### [Renewal Booking Amount USD](renewal-booking-amount-usd.md)

Total booked sales amount in US dollars for renewal transactions.

**Formula**: `SUM(CASE WHEN bookings.is_renewal = 1 THEN bookings.booking_amount_usd ELSE 0 END)`

---

### [Net New Booking Amount USD](net-new-booking-amount-usd.md)

Total booked sales amount in US dollars for non-renewal transactions.

**Formula**: `SUM(CASE WHEN bookings.is_renewal = 0 THEN bookings.booking_amount_usd ELSE 0 END)`

---

## Average Measures

### [Average Discount Pct](average-discount-pct.md)

Average discount applied to booked items or services, stored as a fractional percentage.

**Formula**: `AVG(bookings.discount_pct)`

---

### [Average Selling Price USD](average-selling-price-usd.md)

Average booked revenue per unit sold in US dollars.

**Formula**: `SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)`

---

### [Average Booking Value USD](average-booking-value-usd.md)

Average booking value in US dollars per distinct booking transaction.

**Formula**: `SUM(bookings.booking_amount_usd) / NULLIF(COUNT(DISTINCT bookings.booking_id), 0)`

---

## Measure Summary

| Measure | Category | Aggregation | Formula |
|---------|----------|-------------|---------|
| [Booking Count](booking-count.md) | Volume | COUNT | COUNT(bookings.booking_id) |
| [Distinct Order Count](distinct-order-count.md) | Volume | COUNT DISTINCT | COUNT(DISTINCT bookings.order_number) |
| [Total Quantity](total-quantity.md) | Volume | SUM | SUM(bookings.quantity) |
| [Total Booking Amount USD](total-booking-amount-usd.md) | Revenue | SUM | SUM(bookings.booking_amount_usd) |
| [Total ACV USD](total-acv-usd.md) | Revenue | SUM | SUM(bookings.acv_usd) |
| [Total TCV USD](total-tcv-usd.md) | Revenue | SUM | SUM(bookings.tcv_usd) |
| [Renewal Booking Amount USD](renewal-booking-amount-usd.md) | Revenue | SUM | SUM(CASE WHEN is_renewal = 1...) |
| [Net New Booking Amount USD](net-new-booking-amount-usd.md) | Revenue | SUM | SUM(CASE WHEN is_renewal = 0...) |
| [Average Discount Pct](average-discount-pct.md) | Average | AVG | AVG(bookings.discount_pct) |
| [Average Selling Price USD](average-selling-price-usd.md) | Average | CALCULATED | SUM(amount) / SUM(quantity) |
| [Average Booking Value USD](average-booking-value-usd.md) | Average | CALCULATED | SUM(amount) / COUNT(booking_id) |

---

## Navigation

- [Back to Main Index](../index.md)
- [Metrics Overview](../metrics.md)
- [Semantic Summary](../semantic_summary.md)
- [Entities Index](../entities/index.md)
- [Bookings Entity](../entities/bookings.md)
