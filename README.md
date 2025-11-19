CODE:
-- 1. CATEGORY TABLE
CREATE TABLE categories (
    category_id INT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL UNIQUE
);

-- 2. CUSTOMER TABLE
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(20),
    address TEXT
);

-- 3. PRODUCT TABLE
CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL,
    category_id INT,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- 4. ORDER TABLE
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- 5. ORDER ITEMS TABLE (Many-to-Many)
CREATE TABLE order_items (
    order_item_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);..... readme file give me

Here is a README file to accompany your SQL database schema for an e-commerce system with categories, customers, products, orders, and order items, including the many-to-many relationship implementation:

***

# E-commerce Database Schema README

## Overview
This database schema is designed to support a basic e-commerce application. It captures data related to product categories, customers, products, orders, and order items. The schema includes relationships between tables, including a many-to-many relationship between orders and products via the order_items table.

## Tables and Relationships

### 1. Categories Table
- Stores product categories.
- Columns:
  - category_id: Primary key, auto-increment integer.
  - category_name: Unique name of the category.
- Used to categorize products.

### 2. Customers Table
- Stores customer details.
- Columns:
  - customer_id: Primary key, auto-increment integer.
  - customer_name: Customer's full name.
  - email: Unique email address.
  - phone: Optional phone number.
  - address: Optional address text.

### 3. Products Table
- Stores product details.
- Columns:
  - product_id: Primary key, auto-increment integer.
  - product_name: Name of the product.
  - price: Product price with two decimal precision.
  - stock: Quantity available.
  - category_id: Foreign key referencing categories.category_id.
- Each product belongs to a single category (many-to-one relationship).

### 4. Orders Table
- Stores customer orders.
- Columns:
  - order_id: Primary key, auto-increment integer.
  - customer_id: Foreign key referencing customers.customer_id.
  - order_date: Date of the order.
  - total_amount: Total price for the order (can be calculated or stored).
- Each order belongs to one customer (many-to-one relationship).

### 5. Order Items Table
- Implements many-to-many relationship between orders and products.
- Columns:
  - order_item_id: Primary key, auto-increment integer.
  - order_id: Foreign key referencing orders.order_id.
  - product_id: Foreign key referencing products.product_id.
  - quantity: Number of units ordered.
  - price: Price at time of order (to handle price changes).
- Each order can contain multiple products, and each product can appear in multiple orders.

## Relationships Summary
- Categories to Products: One-to-Many
- Customers to Orders: One-to-Many
- Orders to Products: Many-to-Many via Order Items

## Usage Notes
- The order_items table is critical for tracking product quantities and prices within each order.
- Use foreign keys to maintain referential integrity.
- The schema supports extensibility such as adding status columns, payment details, or more customer info.
- To calculate total order amount dynamically, sum prices of order_items multiplied by their quantities.

## Example Query
Select all products in a given order:
sql
SELECT p.product_name, oi.quantity, oi.price
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
WHERE oi.order_id = 123;

OUTPUT:
![Uploading Screenshot 2025-11-19 190927.png…]()


