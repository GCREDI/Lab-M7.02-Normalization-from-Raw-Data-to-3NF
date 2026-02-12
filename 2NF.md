# Second Normal Form (2NF)

To remove partial dependencies, we separate data into logical tables.

## 1. customers

- customer_id (PK)
- customer_name
- customer_city

## 2. products

- product_id (PK)
- product_name
- product_price

## 3. orders

- order_id (PK)
- customer_id (FK)

## 4. order_items

- order_id (PK, FK)
- product_id (PK, FK)
- quantity

Relationships:

orders.customer_id → customers.customer_id
order_items.order_id → orders.order_id
order_items.product_id → products.product_id

What 2NF fixes:

- Removes duplicated customer data
- Removes duplicated product data
- Eliminates partial dependencies
