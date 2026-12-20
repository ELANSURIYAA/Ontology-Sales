---
title: Bookings to Dates
type: relationship
description: Many-to-one relationship connecting booking transactions to date dimension
resource: relationships
tags: [okf, relationship, bookings, dates, time]
timestamp: 2026-07-28T00:00:00Z
---

# Bookings to Dates

## Business Description

This relationship connects booking transactions to their associated booking dates. Each booking transaction is associated with one date, which provides calendar and fiscal time attributes for time-based analysis.

This relationship enables analysis of booking performance over time, including trend analysis, seasonality patterns, and period-based reporting using both calendar and fiscal time hierarchies.

---

## Relationship Details

**Relationship Name**: bookings_to_dates

**Source Entity**: [Bookings](../entities/bookings.md)

**Target Entity**: [Dates](../entities/dates.md)

**Relationship Type**: many_to_one

**Cardinality**: Many bookings can be associated with one date

---

## Technical Mapping

**Join Condition**:
```
bookings.date_key = dates.date_key
```

**Source Table**: quotetobooking.fact_bookings

**Target Table**: quotetobooking.dim_date

**Join Keys**:
- **Left (Bookings)**: date_key
- **Right (Dates)**: date_key

---

## Business Use Cases

### Time Series Analysis

Analyze booking trends over time:
- Track daily, monthly, quarterly, and yearly booking trends
- Identify seasonal patterns and booking cycles
- Monitor booking velocity and momentum

### Fiscal Period Reporting

Generate fiscal period reports:
- Track fiscal year performance against targets
- Compare fiscal quarter results
- Monitor fiscal period progression

### Year-over-Year Comparison

Compare performance across years:
- Calculate fiscal year-over-year growth rates
- Compare calendar year performance
- Evaluate quarter-over-quarter trends

### Seasonality Analysis

Identify seasonal booking patterns:
- Analyze monthly booking patterns
- Identify end-of-quarter and end-of-year patterns
- Track seasonal product preferences

---

## Analytical Queries

### Booking Amount by Fiscal Year

```sql
SELECT 
    dates.fiscal_year,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year
ORDER BY dates.fiscal_year
```

### Booking Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    COUNT(bookings.booking_id) AS booking_count,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

### Monthly Booking Pattern

```sql
SELECT 
    dates.month_name,
    AVG(bookings.booking_amount_usd) AS avg_booking_amount,
    COUNT(bookings.booking_id) AS avg_booking_count
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.month_name
ORDER BY dates.month_name
```

---

## Related Concepts

- [Fiscal Period](../glossary/fiscal-period.md) — Fiscal reporting period for financial and sales analysis
- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Booking Date — Date when the booking transaction was completed
- Fiscal Year — Financial reporting year
- Fiscal Quarter — Financial reporting quarter

---

## Related Measures

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md)
- [Total ACV USD](../measures/total-acv-usd.md)
- [Total TCV USD](../measures/total-tcv-usd.md)
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md)
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md)
- [Booking Count](../measures/booking-count.md)

---

## Semantic Links

- [Relationships Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Dates Entity](../entities/dates.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Fiscal Period Glossary](../glossary/fiscal-period.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Relationship Name**: bookings_to_dates
- **Source Entity**: bookings
- **Target Entity**: dates
- **Relationship Type**: many_to_one
- **Join Key**: date_key
- **Source Table**: quotetobooking.fact_bookings
- **Target Table**: quotetobooking.dim_date
