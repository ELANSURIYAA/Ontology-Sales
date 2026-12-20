---
title: Booking Transaction
type: glossary
description: Completed sales booking event representing a finalized sales transaction
resource: glossary
tags: [okf, glossary, booking, transaction, sales, event]
timestamp: 2026-07-28T00:00:00Z
---

# Booking Transaction

## Business Definition

A Booking Transaction represents a completed sales booking event. It is a finalized sales transaction that has been recorded in the system, capturing the sale of products or services to a customer along with all associated financial measures and dimensional context.

---

## Business Meaning

A Booking Transaction signifies:
- A completed sales event
- Revenue recognition point
- Commitment from customer to purchase
- Basis for revenue reporting and analysis
- Foundation for sales performance measurement

---

## Technical Mapping

**Source Entity**: [Booking Transaction](../entities/booking-transaction.md)  
**Source Table**: quotetobooking.fact_bookings  
**Primary Key**: booking_id

---

## Synonyms

- Booking
- Sales Booking
- Completed Booking
- Booking Event
- Sales Transaction

---

## Related Concepts

- [Renewal](./renewal.md) - Type of booking transaction
- [Net New Business](./net-new-business.md) - Type of booking transaction
- [ACV](./acv.md) - Financial measure of booking
- [TCV](./tcv.md) - Financial measure of booking

---

## Characteristics

A Booking Transaction includes:
- Unique booking identifier
- Order number and line number
- Customer information
- Product information
- Partner and channel information
- Geographic territory
- Sales representative
- Contract terms
- Financial measures (booking amount, ACV, TCV)
- Quantity and pricing details
- Booking date

---

## Business Rules

1. Each booking transaction must have a unique identifier
2. Booking transactions represent completed bookings only
3. Each booking is associated with a specific date
4. Each booking references valid dimension records
5. Booking amounts are recorded in US dollars
6. Each booking is classified as either renewal or net new business

---

## Lifecycle

1. **Quote** - Initial pricing and proposal
2. **Order** - Customer commitment to purchase
3. **Booking** - Completed transaction recorded in system
4. **Revenue Recognition** - Financial accounting of booking

---

## Usage Context

Booking Transactions are used for:
- Sales performance measurement
- Revenue reporting and analysis
- Quota attainment tracking
- Commission calculation
- Pipeline conversion analysis
- Trend analysis and forecasting

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Core sales booking analysis
- [Revenue Management](../domains/revenue-management.md) - Financial metrics and revenue

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Entity: Booking Transaction →](../entities/booking-transaction.md)
- [View Related Concepts: Renewal →](./renewal.md)
- [View Related Concepts: Net New Business →](./net-new-business.md)
