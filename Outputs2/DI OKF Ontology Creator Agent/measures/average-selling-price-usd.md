---
title: Average Selling Price USD
type: measure
description: Average booked revenue per unit sold in US dollars
resource: measures
tags: [okf, measure, average, price, usd]
timestamp: 2026-07-28T00:00:00Z
---

# Average Selling Price USD

## Business Definition

Average Selling Price USD measures the average booked revenue per unit sold in US dollars. This calculated metric provides insight into effective unit pricing after discounts and represents the actual revenue realized per unit across all booking transactions.

This measure is essential for tracking pricing trends, evaluating pricing strategies, and understanding revenue per unit performance.

---

## Formula

```sql
SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0)
```

**Dialect**: ANSI_SQL

---

## Aggregation

**Type**: CALCULATED

**Calculation**: Total Booking Amount USD divided by Total Quantity

**Base Fields**: 
- bookings.booking_amount_usd
- bookings.quantity

---

## Related Entities

**Primary Entity**: [Bookings](../entities/bookings.md)

**Dimensional Analysis**: This measure can be analyzed across all dimension entities:
- [Customers](../entities/customers.md) — Average selling price by customer, segment, industry
- [Products](../entities/products.md) — Average selling price by product, family, technology domain
- [Partners](../entities/partners.md) — Average selling price by partner, type, tier
- [Geographies](../entities/geographies.md) — Average selling price by region, theater, country
- [Sales Representatives](../entities/sales-representatives.md) — Average selling price by sales rep, team, role
- [Contracts](../entities/contracts.md) — Average selling price by contract type, term
- [Dates](../entities/dates.md) — Average selling price by fiscal year, quarter, month

---

## Related Domains

- [Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)

---

## Business Use Cases

### Pricing Trend Analysis

Track pricing trends over time:
- Monitor average selling price trends by product
- Identify pricing erosion or improvement
- Compare pricing across time periods

### Product Pricing Analysis

Analyze product-level pricing:
- Compare average selling prices across products
- Evaluate pricing by product family
- Identify pricing opportunities and risks

### Geographic Pricing Analysis

Analyze pricing by geography:
- Compare average selling prices across regions
- Identify geographic pricing variations
- Evaluate pricing consistency across markets

### Channel Pricing Analysis

Analyze pricing by channel:
- Compare average selling prices across partner types
- Evaluate channel pricing strategies
- Identify channel pricing opportunities

---

## Related Measures

- [Total Booking Amount USD](total-booking-amount-usd.md) — Total booking amount
- [Total Quantity](total-quantity.md) — Total units sold
- [Average Discount Pct](average-discount-pct.md) — Average discount percentage
- [Booking Count](booking-count.md) — Count of bookings

---

## Calculation Examples

### Overall Average Selling Price

```sql
SELECT 
    SUM(booking_amount_usd) / NULLIF(SUM(quantity), 0) AS avg_selling_price_usd
FROM bookings
```

### Average Selling Price by Product

```sql
SELECT 
    products.product_name,
    SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0) AS avg_selling_price_usd
FROM bookings
JOIN products ON bookings.product_key = products.product_key
GROUP BY products.product_name
ORDER BY avg_selling_price_usd DESC
```

### Average Selling Price Trend by Fiscal Quarter

```sql
SELECT 
    dates.fiscal_year,
    dates.fiscal_quarter,
    SUM(bookings.booking_amount_usd) / NULLIF(SUM(bookings.quantity), 0) AS avg_selling_price_usd
FROM bookings
JOIN dates ON bookings.date_key = dates.date_key
GROUP BY dates.fiscal_year, dates.fiscal_quarter
ORDER BY dates.fiscal_year, dates.fiscal_quarter
```

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) — Individual completed sales booking event
- Average Selling Price — Average revenue per unit sold
- Unit Price — Price per individual unit
- Price Realization — Actual price achieved after discounts

---

## Semantic Links

- [Measures Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Metrics Overview](../metrics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Measure Name**: average_selling_price_usd
- **Measure Type**: Average
- **Aggregation**: CALCULATED
- **Base Entity**: bookings
- **Base Fields**: booking_amount_usd, quantity
- **Currency**: USD
- **SQL Dialect**: ANSI_SQL
