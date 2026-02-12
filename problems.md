# Problem Identification – orders_raw

## 1. Repeated Data (Duplication)

Customer data is repeated:
Example:
Order 1001:
John Smith - New York appears multiple times.

Product data is repeated:
Laptop - 1200 appears multiple times.

Why is this a problem?
- Wastes storage
- Risk of inconsistent updates

---

## 2. Update Anomalies

If John Smith changes city:
We must update multiple rows.
If we forget one row → inconsistent data.

---

## 3. Insert Anomalies

We cannot insert:
- A new customer without creating an order.
- A new product without an order.

---

## 4. Delete Anomalies

If we delete order 1003,
we might lose the only record of that customer.

---

## 5. Partial Dependencies

If primary key is (order_id + product_name):

customer_name depends only on order_id.
product_price depends only on product_name.

This violates 2NF.

---

## 6. Transitive Dependencies

customer_city depends on customer_name.
customer_name depends on order_id.

So customer_city indirectly depends on order_id.

This violates 3NF.
