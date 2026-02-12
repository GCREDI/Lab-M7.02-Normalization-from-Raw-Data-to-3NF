# Third Normal Form (3NF)

To remove transitive dependencies, we separate city data.

## 1. cities

- city_id (PK)
- city_name

## 2. customers

- customer_id (PK)
- customer_name
- city_id (FK)

## 3. products

- product_id (PK)
- product_name
- product_price

## 4. orders

- order_id (PK)
- customer_id (FK)

## 5. order_items

- order_id (PK, FK)
- product_id (PK, FK)
- quantity
- unit_price

Improvements in 3NF:

- No duplicated city names
- Better data consistency
- Eliminates transitive dependencies
- Improved referential integrity
