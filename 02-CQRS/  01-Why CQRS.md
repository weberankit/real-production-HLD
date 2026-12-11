
Why CQRS? Understanding the Problem

1. Problem Statement

Imagine we are building an e-commerce application like Amazon.

Different users perform different operations.

Seller:

Publish a product.

Update product details.

Delete a product.

Update product prices.

Consumer:

Search products.

View product details.

Check order history.

Read reviews.

Check payment status.

As the application grows, thousands or millions of users may perform these operations simultaneously.

Now we have two types of database workloads:

Read operations.

Write operations.

2. Understand Read and Write Operations

Read (Query)

A query retrieves existing information without changing the stored data.

SELECT * FROM products;

SELECT * FROM orders;

SELECT * FROM users;

Common HTTP method:

GET /products
GET /orders

Write (Command)

A command changes the existing data or creates new data.

INSERT INTO products (name, price)
VALUES ('Laptop', 50000);

UPDATE products
SET price = 45000
WHERE id = 1;

DELETE FROM products
WHERE id = 1;

Common HTTP methods:

POST /products
PUT /products/1
PATCH /products/1
DELETE /products/1

3. Rough Solution: Use One Database

Initially, we can use one database for everything.

             Application
                  |
          -----------------
          |               |
       Read API        Write API
          |               |
          -----------------
                  |
              Database

Example:

When a consumer searches for a product:

Backend receives a GET request.

It executes a SELECT query.

Database returns the products.

When a seller publishes a product:

Backend receives a POST request.

It executes an INSERT query.

Database saves the product.

This approach is simple and works well for small applications.

Examples:

TODO application.

Small CRUD application.

Applications with limited traffic.

4. Why Does This Become a Problem?

Imagine our application grows.

Thousands of users search for products.

Thousands of users check product details.

Other users place orders.

Sellers update products.

Users submit reviews.

All these operations use the same database.

Now read and write workloads compete for database resources.

Possible problems:

Database resource contention.

Increased query latency.

Heavy read queries affecting write performance.

Heavy write workloads affecting read performance.

Different scaling requirements.

The actual problem:

Reading and writing have different workloads, but we are forcing one database setup to handle both.

5. Identify the Requirement

Before choosing an architecture, understand the workload.

For example:

Total requests = 100%

Read requests  = 80%
Write requests = 20%

These numbers are just an example.

The important observation is that read and write workloads may have different traffic patterns and performance requirements.

Question to solve:

Can we optimize reading and writing independently?

That leads us to CQRS.