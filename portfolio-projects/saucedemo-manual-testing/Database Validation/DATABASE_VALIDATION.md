# Technical Edge: Backend & Database Validation Concepts

**Author:** Aryan Massoudy  
**Focus:** Demonstrating my SQL and Backend Data Verification Skills  


## Overview
While manual functional testing verifies the user interface, quality assurance often requires verifying that user actions correctly write and update data in the database. As a QA junior with a technical background, I utilize SQL to perform data integrity checks.


## Example Scenario: User Registration & Order Flow

Example of testing a checkout workflow where a user submits their order details. Below is an example of how I validates backend data persistence using SQL queries.

### 1. Verifying User Table Entry After Registration
When a new customer registers on our platform, I must be able to verify that the user record is properly hashed and stored in the database.

```sql
-- Check if the newly registered user exists in the database
SELECT user_id, username, email, created_at, is_active 
FROM users 
WHERE email = 'test_customer@example.com';
```

### 2. Verifying  Order and Inventory Consistency after Checkout
After completing a purchase on the frontend, I must be able to confirm two things:

 An order record was created with the correct total amount.

2. The product stock was decremented accordingly.


```sql
-- 1. Verify order creation and linkage to the customer
SELECT o.order_id, o.user_id, o.total_amount, o.order_status, o.created_at
FROM orders o
JOIN users u ON o.user_id = u.user_id
u.email = 'test_customer@example.com'
ORDER BY o.created_at DESC 
LIMIT 1;

-- 2.Verify inventory stock reduction for purchased items
SELECT product_id, product_name, stock_quantity 
FROM inventory 
WHERE product_id IN (
    SELECT product_id 
    FROM order_items 
    WHERE order_id = 'ORD-98765'
);
```

By combining manual test execution with  SQL queries, I can isolate whether a bug originates in the frontend or within the backend data.