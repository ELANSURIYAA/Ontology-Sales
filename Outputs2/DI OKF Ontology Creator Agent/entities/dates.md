---
title: Dates
type: entity
description: Dimension entity providing calendar and fiscal time attributes for booking analysis
resource: entities
tags: [okf, entity, dimension, dates, time, calendar, fiscal]
timestamp: 2026-07-28T00:00:00Z
---

# Dates

## Business Definition

The Dates entity provides calendar and fiscal time attributes used to analyze bookings across reporting periods, years, quarters, and months. This dimension enables time-based analysis of booking transactions using both calendar and fiscal time hierarchies.

Each date record represents a unique calendar date with associated fiscal and calendar attributes used for time series analysis, trend tracking, and period-based reporting.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_date

**Source Columns**:
- date_key
- full_date
- month_name
- calendar_year
- fiscal_year
- fiscal_quarter
- fiscal_period_seq

---

## Attributes

### Surrogate Key

- **date_key** — Intelligent date key in YYYYMMDD form used to join booking records to the date dimension

### Date Attributes

- **full_date** — Actual calendar date represented by the date record

### Calendar Attributes

- **month_name** — Name of the calendar month for the date
- **calendar_year** — Calendar year associated with the date

### Fiscal Attributes

- **fiscal_year** — Fiscal year used for financial and sales reporting
- **fiscal_quarter** — Fiscal quarter used for period-based reporting and analysis
- **fiscal_period_seq** — Sequential number representing the fiscal reporting period in order

---

## Primary Keys

- **date_key**

---

## Foreign Keys

None — This is a dimension entity

---

## Relationships

- [Bookings to Dates](../relationships/bookings-to-dates.md) — Many bookings can be associated with one date

---

## Measures

All booking-related measures can be analyzed by date attributes:

- [Booking Count](../measures/booking-count.md) — Count of bookings by date
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total booking amount by date
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV by date
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV by date
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Renewal revenue by date
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Net new revenue by date

---

## Related Concepts

- [Fiscal Period](../glossary/fiscal-period.md) — Fiscal reporting period for financial and sales analysis
- [Booking Transaction](../glossary/booking-transaction.md) — Transactions associated with dates
- Booking Date — Date when the booking transaction was completed
- Fiscal Year — Financial reporting year
- Fiscal Quarter — Financial reporting quarter

---

## Business Rules

1. **Unique Date Key**: Each date record must have a unique date_key in YYYYMMDD format
2. **Date Key Format**: date_key should be an integer in YYYYMMDD format (e.g., 20260728 for July 28, 2026)
3. **Full Date**: full_date should be a valid calendar date
4. **Month Name**: month_name should contain valid month names (January through December)
5. **Calendar Year**: calendar_year should be a valid four-digit year
6. **Fiscal Year**: fiscal_year should be a valid four-digit fiscal year
7. **Fiscal Quarter**: fiscal_quarter should contain valid quarter identifiers (e.g., Q1, Q2, Q3, Q4)
8. **Fiscal Period Sequence**: fiscal_period_seq should be a sequential integer representing period order
9. **Date Consistency**: full_date should be consistent with date_key

---

## Usage Guidelines

### Time Series Analysis

Analyze booking trends over time:
- Track booking amounts by day, month, quarter, or year
- Identify seasonal patterns and trends
- Compare performance across time periods

### Fiscal Period Analysis

Analyze bookings by fiscal periods:
- Track fiscal year performance
- Compare fiscal quarter results
- Monitor fiscal period trends using fiscal_period_seq

### Calendar Analysis

Analyze bookings by calendar attributes:
- Compare calendar year performance
- Track monthly booking patterns
- Identify day-of-week or day-of-month patterns

### Year-over-Year Comparison

Compare performance across years:
- Compare fiscal year-over-year growth
- Track calendar year-over-year trends
- Evaluate quarter-over-quarter performance

### Period-Based Reporting

Support period-based business reporting:
- Generate fiscal quarter reports
- Track monthly performance against targets
- Monitor fiscal period progression

---

## Analytical Use Cases

1. **Trend Analysis** — Track booking trends over time using fiscal and calendar attributes
2. **Seasonality Analysis** — Identify seasonal booking patterns by month and quarter
3. **Year-over-Year Growth** — Compare fiscal and calendar year performance
4. **Quarter-over-Quarter Analysis** — Track quarterly booking trends and growth
5. **Monthly Performance** — Monitor monthly booking performance against targets
6. **Fiscal Period Tracking** — Track performance across sequential fiscal periods
7. **Booking Velocity** — Measure booking velocity and momentum over time
8. **Forecast Accuracy** — Compare actual bookings to forecasts by period
9. **Pipeline Conversion** — Track pipeline conversion rates over time
10. **End-of-Period Analysis** — Analyze end-of-quarter and end-of-year booking patterns

---

## Semantic Links

- [Entity Index](index.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Bookings Entity](bookings.md)
- [Bookings to Dates Relationship](../relationships/bookings-to-dates.md)
- [Fiscal Period Glossary](../glossary/fiscal-period.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Entity Name**: dates
- **Entity Type**: Dimension
- **Dimension Type**: Time Dimension
- **Primary Key**: date_key
- **Attribute Count**: 7
- **Hierarchy Levels**: Multiple (fiscal and calendar hierarchies)
- **Source System**: quotetobooking
- **Source Table**: quotetobooking.dim_date
- **Related Fact**: bookings
