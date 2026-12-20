---
title: Time Intelligence Domain
type: domain
description: Calendar and fiscal period management for time-based analysis
resource: domains
tags: [okf, domain, time, calendar, fiscal, period]
timestamp: 2026-07-28T00:00:00Z
---

# Time Intelligence Domain

## Business Description

The Time Intelligence domain encompasses calendar and fiscal period management for time-based analysis. It provides calendar and fiscal time attributes used to analyze bookings across reporting periods, years, quarters, and months, enabling temporal analysis and trend tracking.

---

## Business Purpose

This domain enables organizations to:

- Analyze booking and revenue trends over time
- Support fiscal period reporting and analysis
- Enable year-over-year and quarter-over-quarter comparisons
- Track performance against fiscal targets and quotas
- Provide calendar and fiscal date context for all transactions
- Support time-based aggregation and drill-down

---

## Related Entities

### Primary Entity
- [Date](../entities/date.md) - Calendar and fiscal time periods for temporal analysis

### Related Entities
- [Booking Transaction](../entities/booking-transaction.md) - Booking date for time-based transaction analysis

---

## Related Measures

All measures can be analyzed over time using the Date dimension:

- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Revenue trends over time
- [Total ACV USD](../measures/total-acv-usd.md) - ACV trends over time
- [Total TCV USD](../measures/total-tcv-usd.md) - TCV trends over time
- [Booking Count](../measures/booking-count.md) - Transaction volume trends
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal trends
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - New business trends

---

## Related Relationships

- [Bookings to Dates](../relationships/bookings-to-dates.md) - Links booking transactions to date dimension

---

## Key Business Concepts

- [Fiscal Period](../glossary/fiscal-period.md) - Financial reporting period used for performance measurement

---

## Time Attributes

### Date Identity
- **Date Key** - Intelligent date key in YYYYMMDD format
- **Full Date** - Actual calendar date

### Calendar Attributes
- **Month Name** - Calendar month name
- **Calendar Year** - Calendar year

### Fiscal Attributes
- **Fiscal Year** - Fiscal year for financial reporting
- **Fiscal Quarter** - Fiscal quarter for period-based reporting
- **Fiscal Period Seq** - Sequential fiscal period number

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

## Data Lineage

**Source System**: quotetobooking  
**Primary Table**: quotetobooking.dim_date  
**Primary Key**: date_key  
**Type**: Static Dimension (pre-populated date table)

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

Benefits of intelligent date key:
- Human readable
- Sortable
- Efficient for range queries
- No need for date conversion in queries

---

## Fiscal vs Calendar

**Calendar Year**: January 1 - December 31  
**Fiscal Year**: Organization-specific fiscal year definition

The date dimension supports both calendar and fiscal time analysis, enabling reporting aligned with both business operations and financial reporting requirements.

---

## Semantic Links

### Parent Domains
- [Sales Analytics](./sales-analytics.md) - Date dimension for booking time analysis

### Related Domains
- [Revenue Management](./revenue-management.md) - Time-based revenue analysis
- [Customer Management](./customer-management.md) - Customer trends over time
- [Product Management](./product-management.md) - Product performance trends
- [Partner Management](./partner-management.md) - Partner performance trends
- [Geography Management](./geography-management.md) - Geographic trends over time
- [Sales Operations](./sales-operations.md) - Sales rep performance trends
- [Contract Management](./contract-management.md) - Contract term and renewal timing

---

## Navigation

- [← Back to Domains Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Date Entity →](../entities/date.md)
- [View Related Relationships →](../relationships/index.md)
