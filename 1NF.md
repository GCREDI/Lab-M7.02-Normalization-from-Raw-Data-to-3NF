# First Normal Form (1NF)

The original table already satisfies 1NF because:

- Each cell contains atomic values.
- There are no repeating groups inside cells.
- Each row represents a single order item.

Schema in 1NF:

orders_1nf
- order_id
- customer_name
- customer_city
- product_name
- product_price
- quantity

What 1NF fixes:

Ensures no multi-valued attributes.
Each row represents one product in one order.
