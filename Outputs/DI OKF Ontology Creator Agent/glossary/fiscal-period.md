---
title: Fiscal Period
type: glossary
description: Financial reporting period used for performance measurement and reporting
resource: glossary
tags: [okf, glossary, fiscal, period, time, reporting]
timestamp: 2026-07-28T00:00:00Z
---

# Fiscal Period

## Business Definition

A Fiscal Period is a financial reporting period used for performance measurement and reporting. It represents a standardized time interval aligned with the organization's fiscal calendar, used for financial planning, reporting, and performance evaluation.

---

## Business Meaning

Fiscal Period provides:
- Standardized time intervals for reporting
- Alignment with financial planning cycles
- Consistent performance measurement periods
- Framework for quota and target setting
- Basis for period-over-period comparisons

---

## Technical Mapping

**Source Entity**: [Date](../entities/date.md)  
**Source Fields**: fiscal_year, fiscal_quarter, fiscal_period_seq  
**Data Type**: Various (year, quarter, sequence number)

---

## Synonyms

- Reporting Period
- Financial Period
- Fiscal Reporting Period
- Performance Period

---

## Related Concepts

- [Date](../entities/date.md) - Date entity containing fiscal period attributes
- [Time Intelligence](../domains/time-intelligence.md) - Domain managing fiscal periods

---

## Fiscal Period Hierarchy

```
Fiscal Year
└── Fiscal Quarter (Q1, Q2, Q3, Q4)
    └── Fiscal Month/Period
        └── Fiscal Week (optional)
            └── Date
```

---

## Fiscal vs Calendar

**Calendar Period**:
- Follows standard calendar (January 1 - December 31)
- Universal and consistent across organizations
- Used for general business operations

**Fiscal Period**:
- Follows organization-specific fiscal year
- May start in any month (e.g., April 1, July 1, October 1)
- Aligned with financial reporting and planning
- Used for financial statements and performance measurement

---

## Business Rules

1. Fiscal periods are defined by the organization's fiscal calendar
2. Fiscal year may differ from calendar year
3. Fiscal quarters typically contain 3 months each
4. Fiscal period sequence provides chronological ordering
5. All financial reporting uses fiscal periods

---

## Common Fiscal Year Patterns

- **Calendar Year**: January 1 - December 31
- **US Federal Government**: October 1 - September 30
- **UK Government**: April 1 - March 31
- **Retail 4-5-4**: 52-53 week fiscal year with specific week patterns

---

## Usage Context

Fiscal Periods are used for:
- Financial statement reporting
- Quota and target setting
- Performance measurement
- Budget planning and tracking
- Year-over-year comparisons
- Quarterly business reviews

---

## Fiscal Period Attributes

- **Fiscal Year** - Annual fiscal reporting period
- **Fiscal Quarter** - Quarterly fiscal reporting period (Q1, Q2, Q3, Q4)
- **Fiscal Period Seq** - Sequential number for ordering periods
- **Period Start Date** - First day of fiscal period
- **Period End Date** - Last day of fiscal period

---

## Related Domains

- [Time Intelligence](../domains/time-intelligence.md) - Calendar and fiscal period management
- [Sales Analytics](../domains/sales-analytics.md) - Performance measurement by fiscal period
- [Revenue Management](../domains/revenue-management.md) - Revenue reporting by fiscal period

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Entity: Date →](../entities/date.md)
- [View Related Domain: Time Intelligence →](../domains/time-intelligence.md)
