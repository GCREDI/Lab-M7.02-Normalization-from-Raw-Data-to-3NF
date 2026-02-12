# Final Schema Review – 3NF

## Tables and Purpose

cities
Stores city reference data.

customers
Stores customer information.
FK: city_id → cities.city_id

products
Stores product information.

orders
Stores order header.
FK: customer_id → customers.customer_id

order_items
Stores products inside each order.
Composite PK: (order_id, product_id)
FK:
- order_id → orders.order_id
- product_id → products.product_id

---

## Anomalies Resolved

Update anomaly:
Now customer data exists in one place.

Insert anomaly:
We can insert customers or products without orders.

Delete anomaly:
Deleting an order does not delete customer or product data.

---

## Benefits of 3NF

- Reduced redundancy
- Better consistency
- Strong referential integrity
- Cleaner design
