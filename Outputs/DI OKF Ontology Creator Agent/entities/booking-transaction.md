---
title: Booking Transaction
type: entity
description: Individual completed sales booking transactions with financial measures and dimensional links
resource: entities
tags: [okf, entity, fact, booking, transaction, sales]
timestamp: 2026-07-28T00:00:00Z
---

# Booking Transaction

## Business Definition

The Booking Transaction entity captures individual completed sales booking transactions and their associated financial measures, quantities, renewal status, and links to related business dimensions. Each record represents a single booking event with complete financial and dimensional context.

---

## Technical Mapping

**Source Table**: quotetobooking.fact_bookings  
**Entity Type**: Fact  
**Grain**: Individual booking transaction  
**Primary Key**: booking_id

---

## Attributes

### Identity Attributes
- **booking_id** - Unique identifier for an individual booking transaction record
- **order_number** - Sales order number associated with the booking transaction
- **order_line_number** - Line number within the sales order representing the booked item or service

### Foreign Key Attributes
- **date_key** - Foreign key linking the booking transaction to the reporting date dimension
- **customer_key** - Foreign key linking the booking transaction to the customer dimension
- **product_key** - Foreign key linking the booking transaction to the product dimension
- **partner_key** - Foreign key linking the booking transaction to the partner dimension
- **geography_key** - Foreign key linking the booking transaction to the geography dimension
- **sales_rep_key** - Foreign key linking the booking transaction to the sales representative dimension
- **contract_key** - Foreign key linking the booking transaction to the contract dimension

### Classification Attributes
- **booking_type** - Type of booking event, such as new business or renewal
- **is_renewal** - Indicator showing whether the booking transaction is a renewal

### Quantity Attributes
- **quantity** - Number of units, licenses, or services booked in the transaction

### Pricing Attributes
- **unit_list_price_usd** - Standard list price per unit in US dollars before discounts
- **discount_pct** - Discount applied to the booked item or service, stored as a fractional percentage of list price

### Financial Measure Attributes
- **booking_amount_usd** - Total booked sales amount in US dollars after pricing and discount adjustments
- **acv_usd** - Annualized contract value of the booking in US dollars
- **tcv_usd** - Total contract value of the booking over the full contract term in US dollars

---

## Primary Keys

- **booking_id** - Unique identifier for each booking transaction

---

## Foreign Keys

- **date_key** → [Date](./date.md)
- **customer_key** → [Customer](./customer.md)
- **product_key** → [Product](./product.md)
- **partner_key** → [Partner](./partner.md)
- **geography_key** → [Geography](./geography.md)
- **sales_rep_key** → [Sales Representative](./sales-representative.md)
- **contract_key** → [Contract](./contract.md)

---

## Relationships

### Outbound Relationships (Many-to-One)
- [Bookings to Contracts](../relationships/bookings-to-contracts.md) - Links to contract dimension
- [Bookings to Customers](../relationships/bookings-to-customers.md) - Links to customer dimension
- [Bookings to Dates](../relationships/bookings-to-dates.md) - Links to date dimension
- [Bookings to Geographies](../relationships/bookings-to-geographies.md) - Links to geography dimension
- [Bookings to Partners](../relationships/bookings-to-partners.md) - Links to partner dimension
- [Bookings to Products](../relationships/bookings-to-products.md) - Links to product dimension
- [Bookings to Sales Representatives](../relationships/bookings-to-sales-representatives.md) - Links to sales rep dimension

---

## Measures

### Volume Measures
- [Booking Count](../measures/booking-count.md) - Count of booking transactions
- [Distinct Order Count](../measures/distinct-order-count.md) - Count of distinct sales orders
- [Total Quantity](../measures/total-quantity.md) - Total units booked

### Revenue Measures
- [Total Booking Amount USD](../measures/total-booking-amount-usd.md) - Total booked sales amount
- [Total ACV USD](../measures/total-acv-usd.md) - Total annual contract value
- [Total TCV USD](../measures/total-tcv-usd.md) - Total contract value

### Pricing Measures
- [Average Discount Pct](../measures/average-discount-pct.md) - Average discount percentage
- [Average Selling Price USD](../measures/average-selling-price-usd.md) - Average revenue per unit
- [Average Booking Value USD](../measures/average-booking-value-usd.md) - Average booking value

### Business Type Measures
- [Renewal Booking Amount USD](../measures/renewal-booking-amount-usd.md) - Renewal transaction revenue
- [Net New Booking Amount USD](../measures/net-new-booking-amount-usd.md) - New business revenue

---

## Related Concepts

- [Booking Transaction](../glossary/booking-transaction.md) - Completed sales booking event
- [Renewal](../glossary/renewal.md) - Contract renewal transaction
- [Net New Business](../glossary/net-new-business.md) - Non-renewal sales
- [ACV](../glossary/acv.md) - Annual Contract Value
- [TCV](../glossary/tcv.md) - Total Contract Value

---

## Business Rules

1. Each booking transaction must have a unique booking_id
2. Each booking must reference valid dimension keys for all seven dimensions
3. Booking amounts are recorded in US dollars
4. Discount percentage is stored as a fractional value (0.10 = 10%)
5. Each booking is classified as either renewal (is_renewal = 1) or net new (is_renewal = 0)
6. Booking amount = (quantity × unit_list_price_usd) × (1 - discount_pct)
7. ACV represents the annualized value of the booking
8. TCV represents the full contract term value
9. All bookings represent completed transactions only

---

## Data Quality Rules

- booking_id must be unique and not null
- All foreign keys must reference valid dimension records
- booking_amount_usd must be greater than or equal to zero
- quantity must be greater than zero
- discount_pct must be between 0 and 1
- is_renewal must be 0 or 1

---

## Related Domains

- [Sales Analytics](../domains/sales-analytics.md) - Primary domain for booking analysis
- [Revenue Management](../domains/revenue-management.md) - Financial metrics and revenue analysis

---

## Navigation

- [← Back to Entities Index](./index.md)
- [← Back to Main Index](../index.md)
- [View Relationships →](../relationships/index.md)
- [View Measures →](../measures/index.md)
