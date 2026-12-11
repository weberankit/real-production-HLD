Eventual Consistency: Understanding the Trade-off

1. Problem Statement

We introduced SNS to synchronize our databases.

But event processing takes time.

Remember:

Write DB saves data.

An event is published.

SNS delivers the event.

Consumer receives the event.

Read DB processes the event.

Read model gets updated.

This process is asynchronous.

During this period, both databases might contain different information.

2. Understand With an Example

Suppose a seller updates a product price.

Before the update:

Write DB:
Product price = 45000

Read DB:
Product price = 45000

Seller updates the price to 50000.

Write DB successfully saves the new price.

But the event is still being processed.

Time: 10:00:00

Write DB:
Product price = 50000

Read DB:
Product price = 45000

After the event is processed:

Time: 10:00:02

Write DB:
Product price = 50000

Read DB:
Product price = 50000

Now both databases are synchronized.

3. What Is Eventual Consistency?

Eventual Consistency means the read database does not necessarily reflect the latest write immediately.

However, when updates are successfully delivered and processed, the read model eventually catches up.

This temporary difference is a trade-off of asynchronous synchronization.

4. Compare Immediate and Eventual Consistency

Immediate consistency

Eventual consistency

Latest committed data is available immediately under the required consistency guarantees

Read model may temporarily contain old data

May require stronger coordination

Uses asynchronous processing

Can add latency or coordination complexity

Allows independent processing

Useful when immediate correctness is required

Useful when small delays are acceptable

5. Where Is Eventual Consistency Acceptable?

Consider an e-commerce application.

Some operations can tolerate a small delay:

Product recommendations.

Product search indexing.

Product review counts.

Analytics and reporting.

User login statistics.

But some operations require stronger consistency guarantees:

Checking available inventory before accepting an order.

Preventing duplicate payments.

Maintaining correct account balances.

We should not blindly use an eventually consistent read model for every business operation.

The consistency requirement depends on the business operation.

6. Final Architecture

Let's see how our architecture evolved.

Stage 1 — Single Database

Application
     |
  Database

Problem: Read and write workloads compete for database resources.

Stage 2 — CQRS

Application
     |
  -----------
  |         |
Command   Query
  |         |
Write DB  Read DB

Problem: How do we synchronize both databases?

Stage 3 — Event-Driven Architecture

                 Application
                      |
               ----------------
               |              |
            Command          Query
               |              |
            Write DB        Read DB
               |
             Event
               |
              SNS
               |
           Consumer
               |
             Read DB

Now the read side receives asynchronous updates.

Final Understanding

Problem
   |
   v
Single DB handles read + write
   |
   v
Read/write workload becomes difficult to optimize independently
   |
   v
Rough solution:
Separate Read DB and Write DB
   |
   v
New problem:
How to synchronize both databases?
   |
   v
Rough solution:
Directly update both databases
   |
   v
New problem:
Partial failures can leave databases inconsistent
   |
   v
Optimized solution:
Event-driven architecture using SNS
   |
   v
New trade-off:
Events take time to process
   |
   v
Eventual Consistency

7. When Should We Use CQRS?

Consider CQRS when:

Read and write workloads have significantly different requirements.

Read traffic is much higher than write traffic.

Read queries are complex.

Different read and write data models are useful.

Independent read and write scaling provides a real benefit.

Avoid adding CQRS unnecessarily to:

Small CRUD applications.

Simple TODO applications.

Applications with low traffic and straightforward queries.

It introduces additional responsibilities:

Maintaining two models.

Synchronizing data.

Handling event failures.

Retrying failed events.

Handling duplicate event delivery.

Monitoring asynchronous processing.

8. Final Takeaways

CQRS separates Command and Query responsibilities.

A single database is often enough for small applications.

Separate read and write models can be optimized independently.

Separate databases introduce a synchronization problem.

Direct dual writes can fail partially.

Event-driven architecture allows asynchronous communication.

SNS can deliver events to subscribers.

The read model can use a different data structure from the write model.

Eventual consistency means read data may temporarily be stale.

Different business operations have different consistency requirements.

