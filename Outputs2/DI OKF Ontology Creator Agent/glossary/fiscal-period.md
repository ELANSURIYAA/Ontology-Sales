---
title: Fiscal Period
type: glossary
description: Fiscal reporting period used for financial and sales analysis
resource: glossary
tags: [okf, glossary, fiscal-period, time, reporting]
timestamp: 2026-07-28T00:00:00Z
---

# Fiscal Period

## Business Definition

A Fiscal Period is a fiscal reporting period used for financial and sales analysis, typically aligned with the organization's fiscal calendar for consistent period-based reporting. Fiscal periods enable time-based analysis and comparison of business performance using standardized reporting intervals.

Fiscal periods are essential for financial reporting, sales performance tracking, and period-over-period analysis.

---

## Business Meaning

Fiscal periods represent:

- **Reporting Intervals**: Standardized time periods for business reporting
- **Performance Measurement**: Consistent periods for measuring performance
- **Financial Alignment**: Alignment with financial reporting requirements
- **Trend Analysis**: Basis for time-based trend analysis
- **Target Setting**: Periods for setting and tracking targets

---

## Technical Mapping

**Source Fields**:
- dates.fiscal_year
- dates.fiscal_quarter
- dates.fiscal_period_seq

**Source Table**: quotetobooking.dim_date

**Data Type**: String/Integer

---

## Synonyms

- Fiscal Reporting Period
- Financial Period
- Reporting Period
- Fiscal Time Period
- Accounting Period

---

## Related Concepts

- Fiscal Year — Annual fiscal reporting period
- Fiscal Quarter — Quarterly fiscal reporting period
- Fiscal Month — Monthly fiscal reporting period
- Calendar Period — Calendar-based time period
- Reporting Cycle — Recurring reporting schedule
- Period-over-Period Analysis — Comparison across periods

---

## Related Entities

- [Dates](../entities/dates.md) — Entity containing fiscal period attributes
- [Bookings](../entities/bookings.md) — Bookings analyzed by fiscal period

---

## Related Measures

All measures can be analyzed by fiscal period:
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Revenue by fiscal period
- [Total ACV USD](../measures/total-acv-usd.md) — ACV by fiscal period
- [Booking Count](../measures/booking-count.md) — Transaction volume by fiscal period

---

## Fiscal Period Hierarchy

### Fiscal Year

Annual fiscal reporting period:
- **Duration**: 12 months
- **Example**: FY2026, FY2027
- **Usage**: Annual planning, yearly targets, year-over-year comparison

### Fiscal Quarter

Quarterly fiscal reporting period:
- **Duration**: 3 months (typically)
- **Example**: Q1 FY2026, Q2 FY2026, Q3 FY2026, Q4 FY2026
- **Usage**: Quarterly reporting, quarterly targets, quarter-over-quarter comparison

### Fiscal Month

Monthly fiscal reporting period:
- **Duration**: 1 month
- **Example**: January FY2026, February FY2026
- **Usage**: Monthly reporting, monthly targets, month-over-month comparison

### Fiscal Period Sequence

Sequential numbering of fiscal periods:
- **Purpose**: Enable sequential period analysis
- **Example**: Period 1, Period 2, Period 3...
- **Usage**: Trend analysis, cumulative calculations

---

## Fiscal vs. Calendar Periods

### Fiscal Period

Based on organization's fiscal calendar:
- **Start Date**: Can be any month (e.g., February 1, April 1)
- **Alignment**: Aligned with financial reporting
- **Usage**: Financial reporting, sales performance tracking

### Calendar Period

Based on standard calendar:
- **Start Date**: January 1
- **Alignment**: Aligned with calendar year
- **Usage**: General business reporting, external comparisons

### Relationship

Organizations often track both:
- **Fiscal**: For internal financial reporting
- **Calendar**: For external reporting and comparisons

---

## Business Rules

1. **Consistent Definition**: Fiscal periods must be consistently defined across the organization
2. **Non-Overlapping**: Fiscal periods should not overlap
3. **Complete Coverage**: All dates should map to fiscal periods
4. **Sequential**: Fiscal period sequence should be sequential and continuous
5. **Fiscal Year Alignment**: Fiscal quarters and months should align with fiscal year

---

## Analytical Applications

### Period-Based Reporting

- Generate fiscal year, quarter, and month reports
- Track performance against period targets
- Compare actual vs. budget by period

### Trend Analysis

- Analyze booking trends across fiscal periods
- Identify seasonal patterns
- Track growth rates over time

### Period-over-Period Comparison

- Compare fiscal year-over-year performance
- Analyze quarter-over-quarter trends
- Track month-over-month changes

### Cumulative Analysis

- Calculate year-to-date (YTD) metrics
- Track quarter-to-date (QTD) performance
- Monitor cumulative progress against targets

---

## Fiscal Period Metrics

### Period Growth Rate

Growth from one period to the next:
```
Period Growth Rate = ((Current Period - Prior Period) / Prior Period) × 100%
```

### Year-over-Year Growth

Growth compared to same period last year:
```
YoY Growth = ((Current Period - Same Period Last Year) / Same Period Last Year) × 100%
```

### Period Attainment

Performance against period target:
```
Period Attainment = (Actual / Target) × 100%
```

---

## Usage Examples

### Fiscal Year Analysis

```sql
SELECT 
    dates.fiscal_year,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year
ORDER BY dates.fiscal_year
```

### Fiscal Quarter Trend

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

### Sequential Period Analysis

```sql
SELECT 
    dates.fiscal_period_seq,
    SUM(bookings.booking_amount_usd) AS total_booking_amount
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_period_seq
ORDER BY dates.fiscal_period_seq
```

---

## Semantic Links

- [Glossary Index](index.md)
- [Dates Entity](../entities/dates.md)
- [Bookings to Dates Relationship](../relationships/bookings-to-dates.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: Fiscal Period
- **Category**: Time Concept
- **Source Fields**: fiscal_year, fiscal_quarter, fiscal_period_seq
- **Source Entity**: dates
- **Hierarchy**: Fiscal Year → Fiscal Quarter → Fiscal Month
