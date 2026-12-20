---
title: Date
type: entity
description: Calendar and fiscal time periods for temporal analysis
resource: entities
tags: [okf, entity, dimension, date, time, fiscal, calendar]
timestamp: 2026-07-28T00:00:00Z
---

# Date

## Business Definition

The Date entity provides calendar and fiscal time attributes used to analyze bookings across reporting periods, years, quarters, and months. It enables temporal analysis, trend tracking, and time-based aggregation across both calendar and fiscal time hierarchies.

---

## Technical Mapping

**Source Table**: quotetobooking.dim_date  
**Entity Type**: Dimension  
**Primary Key**: date_key  
**Type**: Static Dimension (pre-populated date table)

---

## Attributes

### Identity Attributes
- **date_key** - Intelligent date key in YYYYMMDD form used to join booking records to the date dimension
- **full_date** - Actual calendar date represented by the date record

### Calendar Attributes
- **month_name** - Name of the calendar month for the date
- **calendar_year** - Calendar year associated with the date

### Fiscal Attributes
- **fiscal_year** - Fiscal year used for financial and sales reporting
- **fiscal_quarter** - Fiscal quarter used for period-based reporting and analysis
- **fiscal_period_seq** - Sequential number representing the fiscal reporting period in order

---

## Primary Keys

- **date_key** - Intelligent date key in YYYYMMDD format

---

## Foreign Keys

None - This is a dimension entity

---

## Relationships

### Inbound Relationships (One-to-Many)
- [Bookings to Dates](../relationships/bookings-to-dates.md) - Booking transactions on this date

---

## Measures

All measures can be analyzed over time using the Date dimension:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue trends over time
- [Total ACV USD](../measures/total-acv-usd.md) - ACV trends over time
- [Total TCV USD](../measures/total-tcv-usd.md) - TCV trends over time
- [Booking Count](../measures/booking-count.md) - Transaction volume trends
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal trends
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - New business trends

---

## Related Concepts

- [Fiscal Period](../glossary/fiscal-period.md) - Financial reporting period used for performance measurement

---

## Business Rules

1. Date key uses intelligent YYYYMMDD format for efficient joins
2. Full date represents the actual calendar date
3. Fiscal year and fiscal quarter support financial reporting
4. Fiscal period seq provides sequential ordering of fiscal periods
5. Calendar attributes support calendar-based analysis
6. Date dimension is pre-populated with historical and future dates
7. Each booking transaction must reference a valid date_key

---

## Date Key Format

**Format**: YYYYMMDD  
**Example**: 20260728 represents July 28, 2026

**Benefits of intelligent date key**:
- Human readable
- Sortable
- Efficient for range queries
- No need for date conversion in queries

---

## Time Hierarchies

### Calendar Hierarchy
```
Calendar Year
└── Month Name
    └── Full Date
```

### Fiscal Hierarchy
```
Fiscal Year
└── Fiscal Quarter
    └── Fiscal Period Seq
        └── Full Date
```

---

## Fiscal vs Calendar

**Calendar Year**: January 1 - December 31  
**Fiscal Year**: Organization-specific fiscal year definition

The date dimension supports both calendar and fiscal time analysis, enabling reporting aligned with both business operations and financial reporting requirements.

---

## Data Quality Rules

- date_key must be unique and not null
- date_key must be in YYYYMMDD format
- full_date must not be null
- calendar_year must be a valid year
- fiscal_year must be a valid fiscal year
- fiscal_quarter must be a valid quarter (Q1, Q2, Q3, Q4)
- fiscal_period_seq must be sequential

---

## Analytical Use Cases

1. **Trend Analysis** - Track booking and revenue trends over time
2. **Fiscal Period Reporting** - Report performance by fiscal year, quarter, and period
3. **Year-over-Year Analysis** - Compare performance across calendar or fiscal years
4. **Quarter-over-Quarter Analysis** - Compare quarterly performance trends
5. **Month-over-Month Analysis** - Track monthly performance patterns
6. **Seasonality Analysis** - Identify seasonal booking patterns
7. **Period-to-Date Analysis** - Calculate year-to-date, quarter-to-date metrics
8. **Forecast vs Actual** - Compare actual performance to time-based forecasts

---

## Related Domains

- [Time Intelligence](../domains/time-intelligence.md) - Primary domain for time-based analytics
- [Sales Analytics](../domains/sales-analytics.md) - Date dimension for booking time analysis
- [Revenue Management](../domains/revenue-management.md) - Time-based revenue analysis

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Time Intelligence Domain →](../domains/time-intelligence.md)
- [View Related Relationships →](../relationships/bookings-to-dates.md)
