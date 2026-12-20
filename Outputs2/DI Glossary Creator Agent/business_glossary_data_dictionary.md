# Business Domain Context

Sales domain for Fourth Coffee, covering customers, stores, products, suppliers, orders, and inbound shipments that support retail sales operations.

# Table: customers

## Table Information

| Field | Value |
|--------|-------|
| Table Name | customers |
| Business Term | Customer |
| Business Definition | A person enrolled in Fourth Coffee's customer base who makes purchases and may participate in the loyalty program. |
| Business Category | Customer Management |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| customer_id | Customer Identifier | Unique identifier assigned to each customer. | character varying(20) | Customer Management |
| name | Customer Name | Full name of the customer. | character varying(120) | Customer Management |
| email | Customer Email Address | Unique email address used to contact and identify the customer. | character varying(255) | Customer Management |
| loyalty_tier | Loyalty Tier | Membership level of the customer in the loyalty program, such as Bronze, Silver, Gold, or Platinum. | character varying(20) | Loyalty Program |
| join_date | Customer Join Date | Date when the customer joined the customer program or was first registered. | date | Customer Management |
| total_spend | Lifetime Customer Spend | Total amount the customer has spent across all purchases. | numeric(12,2) | Sales Performance |

---

# Table: orders

## Table Information

| Field | Value |
|--------|-------|
| Table Name | orders |
| Business Term | Sales Order |
| Business Definition | A customer purchase transaction recorded at a store, including payment and fulfillment status. |
| Business Category | Sales Transactions |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| order_id | Order Identifier | Unique identifier assigned to each sales order. | character varying(20) | Sales Transactions |
| customer_id | Customer Identifier | Identifier of the customer who placed the order. | character varying(20) | Customer Management |
| store_id | Store Identifier | Identifier of the store where the order was placed. | character varying(20) | Store Operations |
| timestamp | Order Timestamp | Date and time when the order was created or recorded. | timestamp without time zone | Sales Transactions |
| total | Order Total Amount | Total monetary amount charged for the order. | numeric(12,2) | Sales Transactions |
| status | Order Status | Current processing state of the order, such as placed, processing, completed, cancelled, or refunded. | character varying(20) | Order Fulfillment |
| payment_method | Payment Method | Method used by the customer to pay for the order, such as cash, card, UPI, wallet, or gift card. | character varying(20) | Payments |

---

# Table: order_items

## Table Information

| Field | Value |
|--------|-------|
| Table Name | order_items |
| Business Term | Sales Order Line Item |
| Business Definition | An individual product entry within a sales order showing quantity and selling price. |
| Business Category | Sales Transactions |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| order_id | Order Identifier | Identifier of the sales order containing the line item. | character varying(20) | Sales Transactions |
| product_id | Product Identifier | Identifier of the product sold in the order line item. | character varying(20) | Product Management |
| quantity | Ordered Quantity | Number of units of the product included in the order line item. | integer | Sales Transactions |
| unit_price | Unit Selling Price | Selling price per unit of the product at the time of the order. | numeric(10,2) | Pricing |

---

# Table: products

## Table Information

| Field | Value |
|--------|-------|
| Table Name | products |
| Business Term | Product |
| Business Definition | An item offered by Fourth Coffee for sale, including beverages, coffee beans, pastries, tea, and merchandise. |
| Business Category | Product Management |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| product_id | Product Identifier | Unique identifier assigned to each product. | character varying(20) | Product Management |
| name | Product Name | Display name of the product. | character varying(150) | Product Management |
| category | Product Category | Business classification of the product, such as beverage, coffee beans, tea, pastry, merchandise, or other. | character varying(40) | Product Management |
| price | Standard Product Price | Standard selling price of the product. | numeric(10,2) | Pricing |
| origin | Product Origin | Geographic origin associated with the product, typically used for sourced items such as coffee or tea. | character varying(80) | Sourcing |
| is_organic | Organic Product Indicator | Indicates whether the product is certified or marketed as organic. | boolean | Sustainability |
| supplier_id | Supplier Identifier | Identifier of the supplier providing the product. | character varying(20) | Supplier Management |

---

# Table: shipments

## Table Information

| Field | Value |
|--------|-------|
| Table Name | shipments |
| Business Term | Inbound Shipment |
| Business Definition | A delivery sent from a supplier to a store containing products for replenishment or operational use. |
| Business Category | Supply Chain Logistics |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| shipment_id | Shipment Identifier | Unique identifier assigned to each shipment. | character varying(20) | Supply Chain Logistics |
| supplier_id | Supplier Identifier | Identifier of the supplier that dispatched the shipment. | character varying(20) | Supplier Management |
| store_id | Store Identifier | Identifier of the destination store receiving the shipment. | character varying(20) | Store Operations |
| dispatch_date | Shipment Dispatch Date | Date when the shipment left the supplier location. | date | Supply Chain Logistics |
| arrival_date | Shipment Arrival Date | Date when the shipment arrived at the destination store. | date | Supply Chain Logistics |
| status | Shipment Status | Current movement or delivery state of the shipment, such as preparing, dispatched, in transit, delivered, or cancelled. | character varying(20) | Supply Chain Logistics |
| weight | Shipment Weight | Total recorded weight of the shipment. | numeric(10,2) | Logistics Metrics |

---

# Table: shipment_items

## Table Information

| Field | Value |
|--------|-------|
| Table Name | shipment_items |
| Business Term | Shipment Line Item |
| Business Definition | An individual product entry within a shipment showing the quantity delivered. |
| Business Category | Supply Chain Logistics |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| shipment_id | Shipment Identifier | Identifier of the shipment containing the line item. | character varying(20) | Supply Chain Logistics |
| product_id | Product Identifier | Identifier of the product included in the shipment line item. | character varying(20) | Product Management |
| quantity | Shipped Quantity | Number of units of the product included in the shipment line item. | integer | Inventory Replenishment |

---

# Table: stores

## Table Information

| Field | Value |
|--------|-------|
| Table Name | stores |
| Business Term | Store |
| Business Definition | A physical Fourth Coffee retail location where customer orders are placed and fulfilled. |
| Business Category | Store Operations |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| store_id | Store Identifier | Unique identifier assigned to each store. | character varying(20) | Store Operations |
| name | Store Name | Business name of the store location. | character varying(120) | Store Operations |
| city | Store City | City where the store is located. | character varying(80) | Location Management |
| state | Store State | State or region where the store is located. | character varying(80) | Location Management |
| open_date | Store Opening Date | Date when the store began operations. | date | Store Operations |
| capacity | Store Capacity | Operational or seating capacity of the store. | integer | Store Operations |

---

# Table: suppliers

## Table Information

| Field | Value |
|--------|-------|
| Table Name | suppliers |
| Business Term | Supplier |
| Business Definition | An external organization that provides products or materials to Fourth Coffee stores. |
| Business Category | Supplier Management |

### Columns

| Column Name | Business Term | Business Definition | Data Type | Business Category |
|-------------|---------------|---------------------|-----------|-------------------|
| supplier_id | Supplier Identifier | Unique identifier assigned to each supplier. | character varying(20) | Supplier Management |
| name | Supplier Name | Business name of the supplier organization. | character varying(150) | Supplier Management |
| country | Supplier Country | Country where the supplier is based. | character varying(80) | Supplier Management |
| certification | Supplier Certification | Sustainability or trade certification associated with the supplier, such as organic or fair trade. | character varying(40) | Sustainability |
| rating | Supplier Rating | Business performance or quality rating assigned to the supplier. | numeric(2,1) | Supplier Performance |