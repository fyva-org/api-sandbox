### Order Management System

#### Tables to create 
- users
- products
- orders
- order_items

#### A user can place many orders
- An order contains multiple products
- Product stock must not go below zero
- An order has a status (PENDING, PAID, CANCELLED)
- Payment can succeed or fail

#### Minimum Requirements

- Primary keys
- Foreign keys
- Correct data types
- Constraints:
  - Product price > 0
  - Product stock ≥ 0
- Order status (PENDING, PAID, CANCELLED)
- One order can have many products

#### Evaluation Creteria
- Normalization
- Constraint usage
- FK relationships
- Whether they think about real data integrity