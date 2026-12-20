---
title: Booking Transaction
type: glossary
description: Individual completed sales booking event representing a finalized sales transaction
resource: glossary
tags: [okf, glossary, booking, transaction, sales]
timestamp: 2026-07-28T00:00:00Z
---

# Booking Transaction

## Business Definition

A Booking Transaction is an individual completed sales booking event representing a finalized sales transaction with associated financial measures, quantities, renewal status, and dimensional context. Each booking transaction captures a specific sale that has been completed and recorded in the sales system.

Booking transactions are the fundamental unit of analysis in the sales bookings and revenue analytics semantic model, representing the grain at which sales data is captured and analyzed.

---

## Business Meaning

Booking transactions are critical business events that represent:

- **Completed Sales**: Finalized sales that have been booked and recorded
- **Revenue Recognition**: Transactions eligible for revenue recognition
- **Customer Commitments**: Confirmed customer purchase commitments
- **Sales Performance**: Measurable sales activity and results
- **Contract Execution**: Executed contracts and agreements

---

## Technical Mapping

**Source Entity**: [Bookings](../entities/bookings.md)

**Source Table**: quotetobooking.fact_bookings

**Primary Key**: booking_id

**Grain**: Individual booking transaction record

---

## Synonyms

- Booking
- Booking Event
- Sales Booking
- Completed Booking
- Booked Transaction
- Sales Transaction

---

## Related Concepts

- [ACV](acv.md) — Annual contract value associated with booking
- [TCV](tcv.md) — Total contract value associated with booking
- [Renewal](renewal.md) — Type of booking transaction
- [Net New Business](net-new-business.md) — Type of booking transaction
- Order — Sales order containing one or more booking transactions
- Order Line — Individual line item within an order
- Sales Event — Broader category of sales activities

---

## Related Entities

- [Bookings](../entities/bookings.md) — Entity representing booking transactions
- [Customers](../entities/customers.md) — Customer associated with booking
- [Products](../entities/products.md) — Product associated with booking
- [Partners](../entities/partners.md) — Partner associated with booking
- [Sales Representatives](../entities/sales-representatives.md) — Sales rep associated with booking
- [Contracts](../entities/contracts.md) — Contract associated with booking
- [Dates](../entities/dates.md) — Booking date

---

## Related Measures

All measures in the semantic model are calculated from booking transactions:

- [Booking Count](../measures/booking-count.md) — Count of booking transactions
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) — Total revenue from bookings
- [Total ACV USD](../measures/total-acv-usd.md) — Total ACV from bookings
- [Total TCV USD](../measures/total-tcv-usd.md) — Total TCV from bookings
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) — Revenue from renewal bookings
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) — Revenue from net new bookings

---

## Booking Transaction Attributes

Each booking transaction includes:

### Identifiers

- **booking_id** — Unique identifier for the booking transaction
- **order_number** — Sales order number
- **order_line_number** — Line number within the order

### Financial Attributes

- **booking_amount_usd** — Total booked sales amount
- **acv_usd** — Annual contract value
- **tcv_usd** — Total contract value
- **unit_list_price_usd** — List price per unit
- **discount_pct** — Discount percentage applied

### Quantity Attributes

- **quantity** — Number of units, licenses, or services booked

### Classification Attributes

- **booking_type** — Type of booking event (e.g., new business, renewal)
- **is_renewal** — Indicator showing if booking is a renewal

### Dimensional References

- **customer_key** — Link to customer
- **product_key** — Link to product
- **partner_key** — Link to partner
- **geography_key** — Link to geography
- **sales_rep_key** — Link to sales representative
- **contract_key** — Link to contract
- **date_key** — Link to booking date

---

## Booking Transaction Lifecycle

### 1. Opportunity Stage

Sales opportunity is identified and qualified

### 2. Quote Stage

Quote is generated and presented to customer

### 3. Negotiation Stage

Terms, pricing, and contract details are negotiated

### 4. Booking Stage

**Booking transaction is created** when:
- Customer accepts the quote
- Contract is signed
- Order is placed and confirmed
- Transaction is recorded in sales system

### 5. Revenue Recognition

Booking transaction becomes basis for revenue recognition

---

## Business Rules

1. **Unique Identifier**: Each booking transaction must have a unique booking_id
2. **Completed Status**: Booking transactions represent completed, finalized sales
3. **Required Dimensions**: All dimensional foreign keys must reference valid dimension records
4. **Financial Consistency**: Financial measures (booking amount, ACV, TCV) must be consistent
5. **Positive Values**: Quantity and financial amounts must be non-negative
6. **Renewal Classification**: Each booking must be classified as renewal or net new

---

## Analytical Applications

### Transaction Volume Analysis

- Count booking transactions over time
- Track transaction velocity
- Analyze transaction patterns

### Revenue Analysis

- Aggregate booking amounts
- Track revenue trends
- Compare revenue across dimensions

### Deal Size Analysis

- Calculate average booking values
- Identify large vs. small transactions
- Track deal size trends

### Renewal vs. Net New Analysis

- Separate renewal and net new bookings
- Track renewal rates
- Analyze revenue mix

---

## Semantic Links

- [Glossary Index](index.md)
- [Bookings Entity](../entities/bookings.md)
- [Booking Count Measure](../measures/booking-count.md)
- [Domain: Sales Bookings and Revenue Analytics](../domains/sales-bookings-and-revenue-analytics.md)
- [Back to Main Index](../index.md)

---

## Metadata

- **Term**: Booking Transaction
- **Category**: Transaction Concept
- **Source Entity**: bookings
- **Source Table**: quotetobooking.fact_bookings
- **Grain**: Individual booking transaction
- **Primary Key**: booking_id
