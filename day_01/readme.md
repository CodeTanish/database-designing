# ITCS Database ER Diagram

This document describes the database tables and relationships used to manage the Instagram thrift creator store. It explains each table, the purpose of its fields, and how the tables relate to each other.

## Overview

The database supports two main user groups:
- customers who browse and place orders
- store users who manage products, inventory, orders, and payments

The design focuses on tracking:
- customers and users
- products and inventory
- shopping carts and cart items
- orders and payments

## Tables

### customer
The `customer` table stores information about shoppers. It is used to:
- identify each customer
- connect customers to their carts and orders
- track customer activity and purchase history

Typical fields:
- customer ID
- name
- contact details
- shipping address

### user
The `user` table stores store staff or seller accounts. It is used to:
- manage access to the inventory and order system
- track which user made updates
- record seller activity and administration

Typical fields:
- user ID
- username
- role
- authentication data

### product
The `product` table stores information about each item available in the thrift store. It is used to:
- describe products
- store pricing information
- link products to inventory and orders

Typical fields:
- product ID
- name
- description
- price
- category

### inventory
The `inventory` table tracks stock levels for products. It is used to:
- manage available quantity for each product
- update stock when orders are placed
- help sellers monitor inventory status

Typical fields:
- inventory ID
- product ID
- quantity available
- stock status

### cart
The `cart` table represents a customer’s shopping cart. It is used to:
- hold items the customer intends to purchase
- connect the cart to a specific customer
- allow customers to build orders over time

Typical fields:
- cart ID
- customer ID
- creation date
- status

### cart item
The `cart item` table stores individual products added to a cart. It is used to:
- record which products are in each cart
- record quantity and price per item
- calculate cart totals

Typical fields:
- cart item ID
- cart ID
- product ID
- quantity
- line total

### order
The `order` table stores completed purchases. It is used to:
- capture order details after checkout
- connect orders to customers, carts, and payments
- track order status and delivery progress

Typical fields:
- order ID
- customer ID
- cart ID
- order date
- status

### payment
The `payment` table stores payment records for orders. It is used to:
- record transaction details
- connect payments to specific orders
- track payment history and settlement status

Typical fields:
- payment ID
- order ID
- payment method
- amount
- payment date
- status

## Relationships

- customer → cart
    - Each customer can have one or more carts.
    - A cart belongs to a single customer.

- cart → cart item
    - Each cart contains multiple cart items.
    - Each cart item belongs to one cart.

- cart item → product
    - Each cart item references one product.
    - Products can appear in many cart items.

- product → inventory
    - Each product is tracked in inventory.
    - Inventory records store stock levels for products.

- customer → order
    - Each order belongs to one customer.
    - Customers can place multiple orders.

- cart → order
    - An order is generated from a cart.
    - This preserves the items and quantities selected by the customer.

- order → payment
    - Each order can have one or more payments.
    - Payments record how the order was settled.

## Design Rationale

- Separate `cart` and `order` tables allow customers to build carts without creating an order until checkout.
- The `cart item` table normalizes cart contents and avoids repeating product details.
- The `inventory` table separates product stock tracking from product metadata.
- The `payment` table ensures payment history is linked to orders for accurate financial records.
- Storing `customer` and `user` separately distinguishes buyers from store staff.

This structure supports managing customers, sellers, inventory, orders, and payments in a clear and maintainable way.
