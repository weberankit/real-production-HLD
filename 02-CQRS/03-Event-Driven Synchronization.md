Event-Driven Architecture: Synchronizing Databases

1. Problem Statement

We have:

Write DB for commands.

Read DB for queries.

But whenever the Write DB changes, the Read DB also needs to receive that change.

How do we communicate this change?

2. Rough Solution: Directly Update Both Databases

We might initially think:

Whenever a user creates a product, update both databases.

             Application
                  |
             Create Product
                  |
          -------------------
          |                 |
       Write DB           Read DB
          |                 |
       Save Data         Save Data

Example:

async function createProduct(product) {

    await writeDB.insert(product);

    await readDB.insert(product);

    return "Product created";
}

3. Why Does This Solution Fail?

Imagine:

Write DB successfully saves the product.

Read DB is temporarily unavailable.

The second operation fails.

Now:

Write DB:
Product exists.

Read DB:
Product does not exist.

Both databases contain different information.

This is called a partial failure.

We need another way to communicate changes.

4. Optimized Solution: Event-Driven Architecture

Instead of directly updating both databases, introduce an event-driven system.

The idea:

Whenever something changes in the Write DB, publish an event.

The Read DB subscribes to these events and updates its own data.

Examples:

Product created  → ProductCreated
Product updated  → ProductUpdated
Product deleted  → ProductDeleted

User logged in   → UserLoggedIn
Order placed     → OrderPlaced
Payment updated  → PaymentUpdated

5. Introduce SNS

SNS is an AWS notification and publish/subscribe service.

In our example, we use SNS to communicate events from the write side to subscribers.

Architecture

                  USER
                    |
               Application
                    |
              ---------------
              |             |
           COMMAND         QUERY
              |             |
          Write Model    Read Model
              |             |
           Write DB      Read DB
              |
          Publish Event
              |
             SNS
              |
          Subscribe
              |
           Consumer
              |
          Update Read DB

6. Step-by-Step Execution

Suppose a seller publishes a product.

Step 1 — Request

POST /products

Step 2 — Command Handler

The command handler validates the request and applies business rules.

Step 3 — Save in Write DB

INSERT INTO products (name, price)
VALUES ('Laptop', 50000);

Step 4 — Publish an Event

After successfully saving the product, the system publishes:

{
  "event": "ProductCreated",
  "productId": 101,
  "name": "Laptop",
  "price": 50000
}

Step 5 — SNS Delivers the Event

The read-side consumer receives the event.

Step 6 — Update Read DB

The consumer processes the event and updates the read model.

Now product information becomes available through the Query side
What Did We Achieve?

Write DB stores original records.

Read DB stores information optimized for queries.

Events communicate changes.

Read and write sides can operate independently.

We can add more event subscribers in the future.

But a new question appears:

Does the Read DB receive the event and update immediately?

Not necessarily.

That leads us to Eventual Consistency.