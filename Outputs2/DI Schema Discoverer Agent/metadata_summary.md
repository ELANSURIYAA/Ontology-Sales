# Metadata Summary

| Metric | Value |
| --- | ---: |
| Database Type | PostgreSQL 16 |
| Number of Schemas | 1 |
| Number of Tables | 8 |
| Number of Columns | 45 |
| Number of Primary Keys | 8 |
| Number of Foreign Keys | 9 |
| Number of Views | 0 |
| Number of Procedures/Functions | 0 |
| Number of Triggers | 0 |
| Number of Sequences | 0 |

## Relationships

| Parent Table | Child Table | Referenced Columns | Relationship Type |
| --- | --- | --- | --- |
| customers | orders | customer_id -> customer_id | One-to-Many |
| stores | orders | store_id -> store_id | One-to-Many |
| orders | order_items | order_id -> order_id | One-to-Many |
| products | order_items | product_id -> product_id | One-to-Many |
| suppliers | products | supplier_id -> supplier_id | One-to-Many |
| shipments | shipment_items | shipment_id -> shipment_id | One-to-Many |
| products | shipment_items | product_id -> product_id | One-to-Many |
| stores | shipments | store_id -> store_id | One-to-Many |
| suppliers | shipments | supplier_id -> supplier_id | One-to-Many |

## DDL Definitions

```sql
CREATE TABLE fourth_coffee.customers (
  customer_id character varying(20) NOT NULL,
  name character varying(120) NOT NULL,
  email character varying(255) NOT NULL,
  loyalty_tier character varying(20) NOT NULL,
  join_date date NOT NULL,
  total_spend numeric(12,2) NOT NULL DEFAULT 0,
  CONSTRAINT customers_pkey PRIMARY KEY (customer_id),
  CONSTRAINT customers_email_key UNIQUE (email),
  CONSTRAINT customers_loyalty_tier_check CHECK (loyalty_tier IN ('BRONZE','SILVER','GOLD','PLATINUM')),
  CONSTRAINT customers_total_spend_check CHECK (total_spend >= 0)
);

CREATE TABLE fourth_coffee.orders (
  order_id character varying(20) NOT NULL,
  customer_id character varying(20) NOT NULL,
  store_id character varying(20) NOT NULL,
  timestamp timestamp without time zone NOT NULL,
  total numeric(12,2) NOT NULL,
  status character varying(20) NOT NULL,
  payment_method character varying(20) NOT NULL,
  CONSTRAINT orders_pkey PRIMARY KEY (order_id),
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES fourth_coffee.customers(customer_id),
  CONSTRAINT fk_orders_store FOREIGN KEY (store_id) REFERENCES fourth_coffee.stores(store_id),
  CONSTRAINT orders_payment_method_check CHECK (payment_method IN ('CASH','CARD','UPI','WALLET','GIFT_CARD')),
  CONSTRAINT orders_status_check CHECK (status IN ('PLACED','PROCESSING','COMPLETED','CANCELLED','REFUNDED')),
  CONSTRAINT orders_total_check CHECK (total >= 0)
);

CREATE TABLE fourth_coffee.order_items (
  order_id character varying(20) NOT NULL,
  product_id character varying(20) NOT NULL,
  quantity integer NOT NULL,
  unit_price numeric(10,2) NOT NULL,
  CONSTRAINT order_items_pkey PRIMARY KEY (order_id, product_id),
  CONSTRAINT fk_order_items_order FOREIGN KEY (order_id) REFERENCES fourth_coffee.orders(order_id),
  CONSTRAINT fk_order_items_product FOREIGN KEY (product_id) REFERENCES fourth_coffee.products(product_id),
  CONSTRAINT order_items_quantity_check CHECK (quantity > 0),
  CONSTRAINT order_items_unit_price_check CHECK (unit_price >= 0)
);

CREATE TABLE fourth_coffee.products (
  product_id character varying(20) NOT NULL,
  name character varying(150) NOT NULL,
  category character varying(40) NOT NULL,
  price numeric(10,2) NOT NULL,
  origin character varying(80),
  is_organic boolean NOT NULL DEFAULT false,
  supplier_id character varying(20) NOT NULL,
  CONSTRAINT products_pkey PRIMARY KEY (product_id),
  CONSTRAINT fk_products_supplier FOREIGN KEY (supplier_id) REFERENCES fourth_coffee.suppliers(supplier_id),
  CONSTRAINT products_category_check CHECK (category IN ('COFFEE_BEANS','BEVERAGE','TEA','PASTRY','MERCHANDISE','OTHER')),
  CONSTRAINT products_price_check CHECK (price >= 0)
);

CREATE TABLE fourth_coffee.shipments (
  shipment_id character varying(20) NOT NULL,
  supplier_id character varying(20) NOT NULL,
  store_id character varying(20) NOT NULL,
  dispatch_date date NOT NULL,
  arrival_date date,
  status character varying(20) NOT NULL,
  weight numeric(10,2) NOT NULL,
  CONSTRAINT shipments_pkey PRIMARY KEY (shipment_id),
  CONSTRAINT fk_shipments_supplier FOREIGN KEY (supplier_id) REFERENCES fourth_coffee.suppliers(supplier_id),
  CONSTRAINT fk_shipments_store FOREIGN KEY (store_id) REFERENCES fourth_coffee.stores(store_id),
  CONSTRAINT chk_shipment_dates CHECK (arrival_date IS NULL OR arrival_date >= dispatch_date),
  CONSTRAINT shipments_status_check CHECK (status IN ('PREPARING','DISPATCHED','IN_TRANSIT','DELIVERED','CANCELLED')),
  CONSTRAINT shipments_weight_check CHECK (weight >= 0)
);

CREATE TABLE fourth_coffee.shipment_items (
  shipment_id character varying(20) NOT NULL,
  product_id character varying(20) NOT NULL,
  quantity integer NOT NULL,
  CONSTRAINT shipment_items_pkey PRIMARY KEY (shipment_id, product_id),
  CONSTRAINT fk_shipment_items_shipment FOREIGN KEY (shipment_id) REFERENCES fourth_coffee.shipments(shipment_id),
  CONSTRAINT fk_shipment_items_product FOREIGN KEY (product_id) REFERENCES fourth_coffee.products(product_id),
  CONSTRAINT shipment_items_quantity_check CHECK (quantity > 0)
);

CREATE TABLE fourth_coffee.stores (
  store_id character varying(20) NOT NULL,
  name character varying(120) NOT NULL,
  city character varying(80) NOT NULL,
  state character varying(80) NOT NULL,
  open_date date NOT NULL,
  capacity integer NOT NULL,
  CONSTRAINT stores_pkey PRIMARY KEY (store_id),
  CONSTRAINT stores_capacity_check CHECK (capacity >= 0)
);

CREATE TABLE fourth_coffee.suppliers (
  supplier_id character varying(20) NOT NULL,
  name character varying(150) NOT NULL,
  country character varying(80) NOT NULL,
  certification character varying(40) NOT NULL,
  rating numeric(2,1) NOT NULL,
  CONSTRAINT suppliers_pkey PRIMARY KEY (supplier_id),
  CONSTRAINT suppliers_certification_check CHECK (certification IN ('ORGANIC','FAIR_TRADE','RAINFOREST_ALLIANCE','UTZ','NONE')),
  CONSTRAINT suppliers_rating_check CHECK (rating >= 1 AND rating <= 5)
);
```

```sql
CREATE UNIQUE INDEX customers_email_key ON fourth_coffee.customers USING btree (email);
CREATE UNIQUE INDEX customers_pkey ON fourth_coffee.customers USING btree (customer_id);
CREATE UNIQUE INDEX order_items_pkey ON fourth_coffee.order_items USING btree (order_id, product_id);
CREATE UNIQUE INDEX orders_pkey ON fourth_coffee.orders USING btree (order_id);
CREATE UNIQUE INDEX products_pkey ON fourth_coffee.products USING btree (product_id);
CREATE UNIQUE INDEX shipment_items_pkey ON fourth_coffee.shipment_items USING btree (shipment_id, product_id);
CREATE UNIQUE INDEX shipments_pkey ON fourth_coffee.shipments USING btree (shipment_id);
CREATE UNIQUE INDEX stores_pkey ON fourth_coffee.stores USING btree (store_id);
CREATE UNIQUE INDEX suppliers_pkey ON fourth_coffee.suppliers USING btree (supplier_id);
```