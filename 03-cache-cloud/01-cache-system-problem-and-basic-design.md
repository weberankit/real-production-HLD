System Design: Design a Cache System
1. Understanding the Problem: Why Do We Need Caching?
Problem
Consider an application where users frequently request data from a
database.

For every request: 1. The application sends a query to the database. 2.
The database processes the query. 3. The database returns the result.

If thousands of users request the same data repeatedly, the database has
to process the same queries again and again.

This creates: - Increased database load. - Higher response time. -
Unnecessary repeated database queries. - Potential database bottlenecks.
Solution: Introduce a Cache Layer
Instead of fetching data from the database every time, we can store
frequently accessed data in a cache.

A cache stores frequently used data so that future requests can retrieve
it faster.

Basic architecture:
          User
            |
            v
       Application
            |
            v
          Cache
            |
       Cache Miss
            |
            v
        Database
The application first checks the cache.
- If data exists in the cache → return it.
- If data does not exist → fetch it from the database and update the
  cache.
2. Can We Use a Database for Caching?
Problem
Can we use our existing database as a cache?

Technically, we can store cached data in a database, but it is generally
not the best choice.

A traditional database is designed for persistent storage, whereas
caching focuses on extremely fast data access.

We need a storage system that can serve frequently accessed data with
very low latency.
Solution: Use an In-Memory Data Store
An in-memory data store keeps data in RAM, allowing faster read and
write operations than accessing disk-based storage for every request.
3. Choosing a Cache Technology: Why Redis?
Problem
We need to select a suitable technology for our caching system.

Possible options include: - Redis - Valkey - Memcached
Solution: Choose Redis
For this design, we choose Redis.

Reasons:
1. In-memory storage: Redis primarily stores data in RAM, which
   provides fast read and write operations.
2. Low latency: It is suitable for frequently accessed data.
3. Key-value storage: We can easily store and retrieve data using
   keys.
4. Persistence: Redis supports persistence mechanisms to save data
   to disk.
Is Redis Also a Database?
Yes. Redis is an in-memory data store that can be used as a database,
cache and message broker.

Redis primarily works with memory (RAM), but it also supports
persistence.

It can periodically save snapshots or record write operations to disk.

Important: Persistence helps recover data, but it does not mean
every write is immediately durable. The exact data-loss risk depends on
the persistence configuration.
4. Designing the Cache System
Problem
How will our application interact with Redis and the database?
Solution: Cache-Aside Pattern
We will use the Cache-Aside Pattern (also called Lazy Loading).

In this approach, the application manages cache reads and updates.
Architecture
             User
               |
               v
          Application
               |
               v
             Redis
               |
          +----+----+
          |         |
        HIT        MISS
          |         |
          v         v
       Return    Database
       Data         |
                    v
               Update Redis
                    |
                    v
                Return Data
Working
Case 1: Cache Hit
1. User requests data.
2. Application checks Redis.
3. Data is available.
4. Redis returns the data.
5. Application responds to the user.
Case 2: Cache Miss
1. User requests data.
2. Application checks Redis.
3. Data is not available.
4. Application fetches the data from the database.
5. Application stores the fetched data in Redis.
6. Application returns the data to the user.
The next request for the same data can be served directly from Redis.