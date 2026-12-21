System Design: Design a Cache System --- Cache Management
5. Problem: What If Cached Data Never Expires?
Problem
Suppose we store data in Redis.

Once data enters Redis, it remains there unless we explicitly remove or
update it.

What if users stop requesting that data?

Over time, Redis can fill up with old or unused data.

This creates unnecessary memory consumption.
Solution: TTL (Time To Live)
We can use TTL to automatically expire cached data after a specified
duration.

For example:
Key: user:101
Value: User Information
TTL: 5 minutes
After five minutes, Redis automatically expires the key.

If another request comes after expiration, the application fetches the
data from the database and caches it again.
Why Not Use a Magic Number?
Avoid scattering hardcoded TTL values throughout the application.

Instead, define meaningful, configurable values.
const CACHE_TTL = {
  USER: 300,
  PRODUCT: 600,
  SESSION: 900
};
This makes cache expiration easier to manage.
6. Problem: What If Redis Storage Becomes Full?
Problem
Suppose Redis has limited available memory.

We keep inserting new cached entries:
A → 1 PM
B → 2 PM
C → 8 PM
D → 9 PM
E → New entry
Now Redis does not have enough memory to store another entry.

What should happen?

One approach is to remove an existing entry and make space for the new
one.

But which entry should we remove?

Consider this:
- Entry A is accessed frequently.
- Entry B is accessed occasionally.
- Entry C has not been accessed for a long time.
Removing frequently accessed data is not a good decision because users
may request it again soon.
Solution: Eviction Policies
An eviction policy decides which cached entries should be removed when
Redis needs memory.

Common eviction policies:
1. LRU (Least Recently Used)
Removes the item that has not been accessed for the longest period of
time.

Example:
A → Recently accessed
B → Accessed recently
C → Not accessed for a long time
Redis can remove C first.
2. LFU (Least Frequently Used)
Removes the item with the lowest access frequency.

The idea is that frequently accessed items are more valuable.

Example:
A → Accessed 100 times
B → Accessed 50 times
C → Accessed 2 times
C is a better eviction candidate.
3. FIFO (First In, First Out)
Removes the oldest item added to the cache, regardless of how frequently
or recently it was accessed.
4. Random
Randomly selects an item for removal.

It is simple but does not consider how frequently or recently an item is
used.
Which Policy Should We Use?
For our caching system, we will mostly use LRU.

It is useful when recently accessed data is more likely to be requested
again.
7. Understanding Cache Hit and Cache Miss
Cache Hit
When the requested data is available in Redis, it is called a cache hit.
User → Application → Redis → Data Found
The application returns the cached data.
Cache Miss
When the requested data is not available in Redis, it is called a cache
miss.
User → Application → Redis → Data Not Found
                                  |
                                  v
                               Database
The application fetches the data from the database and updates Redis.
Important: Updating LRU
When an item is accessed successfully, its recent-access information is
updated.

This ensures that frequently or recently accessed data is less likely to
be removed compared to older, unused entries.
8. Problem: What If Too Many Users Request Data at the Same Time?
Problem
Initially, suppose one user requests an API.

The application checks Redis and finds the data.

Now imagine 1,000 users request the same API simultaneously.

The application repeatedly checks Redis.

If the data is missing, multiple requests might try to fetch the same
data from the database simultaneously.

This can create unnecessary database load.
Solution: Cache Warming
We can proactively populate the cache with frequently requested data
before users request it.
or

# System Design: Preventing Cache Stampede Using Redis Lock

## 1. Understanding the Problem

Suppose we have an API that returns product information.

Initially, Redis contains the following:

```text
Key: products:all
Value: Product Data
TTL: 5 minutes
```

Now, after 5 minutes, the cache expires.

At the same time, 1,000 users request the same API.

### What happens?

All 1,000 requests check Redis.

Since the cache has expired, all requests receive a cache miss.

Now every request tries to fetch the same data from the database.

```text
       1,000 Users
            |
            v
       Application
            |
            v
           Redis
            |
        CACHE MISS
            |
     +------+------+------+
     |      |      |      |
     v      v      v      v
    DB     DB     DB     DB
     |      |      |      |
     +------+------+------+
            |
       Same data
```

This creates unnecessary database load.

Even though we introduced Redis to reduce database load, simultaneous cache misses can create another problem.

This problem is called **Cache Stampede** (also known as Thundering Herd).

---

## 2. Solution: Redis Distributed Lock

Instead of allowing every request to fetch data from the database, we can introduce a locking mechanism.

Our goal:

- Only one request should fetch data from the database.
- Other requests should wait for the cache to be updated.
- Once Redis contains the data, other requests should read it directly.

### Architecture

```text
           1,000 Users
                 |
                 v
            Application
                 |
                 v
               Redis
                 |
             Cache MISS
                 |
                 v
            Acquire Lock
                 |
          +------+------+
          |             |
       SUCCESS        FAILED
          |             |
          v             v
      Fetch DB       Wait / Retry
          |             |
          v             |
      Update Redis <----+
          |
          v
       Release Lock
          |
          v
      Return Data
```

### How does it work?

**Step 1: All requests check Redis**

All 1,000 requests check the same cache key.

Since the key has expired, they all get a cache miss.

**Step 2: Requests try to acquire a lock**

We create a separate Redis key:

```text
Lock Key: lock:products:all
```

Only one request should be able to acquire this lock.

**Step 3: One request wins**

Suppose Request 1 successfully acquires the lock.

It now becomes responsible for fetching data from the database.

The remaining 999 requests cannot acquire the lock.

**Step 4: Fetch data from the database**

Request 1 fetches the data:

```text
Application → Database → Product Data
```

**Step 5: Update Redis**

Request 1 stores the result in Redis:

```text
Key: products:all
Value: Product Data
TTL: 300 seconds
```

**Step 6: Release the lock**

Request 1 releases its lock.

**Step 7: Other requests get data**

The remaining requests check Redis again.

Now the data is available, so they return the cached result instead of querying the database.

---

## 3. How Does Redis Lock Work?

Redis provides an atomic operation using `SET` with the `NX` and `PX` options.

```redis
SET lock:products:all unique-token NX PX 10000
```

Understanding the command:

| Option | Meaning |
|---|---|
| SET | Store a key |
| NX | Set only if the key does not already exist |
| PX 10000 | Automatically expire the lock after 10 seconds |

### What happens?

Request 1:

```redis
SET lock:products:all token-1 NX PX 10000
```

Response:

```text
OK
```

Lock acquired!

Request 2:

```redis
SET lock:products:all token-2 NX PX 10000
```

Response:

```text
(nil)
```

Lock already exists. Request 2 cannot acquire it.

Request 3:

```redis
SET lock:products:all token-3 NX PX 10000
```

Response:

```text
(nil)
```

And the same happens with the remaining requests.

**Important:** NX makes the lock acquisition atomic. Only one competing request can successfully create the lock.

---

## 4. Why Do We Need a Unique Token?

Suppose Request 1 acquires the lock.

```text
Lock: lock:products:all
Value: token-1
```

But Request 1 takes longer than expected, and its lock expires.

Now Request 2 acquires the same lock:

```text
Lock: lock:products:all
Value: token-2
```

Suppose Request 1 finishes its work and executes:

```redis
DEL lock:products:all
```

It accidentally deletes Request 2's lock!

This is dangerous.

### Solution: Release Only If We Own the Lock

Before deleting the lock, check whether its stored token matches our token.

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

Now Request 1 cannot delete Request 2's lock.

---

## 5. Important: What Should Other Requests Do?

When Request 1 acquires the lock, the remaining requests have two options:

1. Wait for a short time and check Redis again.
2. Retry after a small delay.

For example:

```text
Request 1 → Acquired Lock → Fetch DB → Update Redis

Request 2 → Wait → Check Redis → Cache HIT

Request 3 → Wait → Check Redis → Cache HIT

Request 4 → Wait → Check Redis → Cache HIT
```

We should use a small retry delay with jitter rather than making all waiting requests continuously poll Redis.

We should also define a maximum waiting time and handle database or lock-acquisition failures.

---

## 6. Important Difference: Cache Warming vs Cache Stampede Prevention

| Cache Warming | Cache Stampede Prevention |
|---|---|
| Preloads data into cache | Coordinates simultaneous cache misses |
| Happens before requests arrive | Happens when requests encounter a cache miss |
| Reduces initial cache misses | Prevents duplicate database queries |
| Example: Preload popular products | Example: 1,000 users request an expired product cache |

### Final Understanding

Cache Warming means preparing Redis before users request data.

Cache Stampede Prevention means coordinating requests when cached data is missing so that only one request performs the expensive database operation.

For our cache-aside system, we can implement Redis locking to prevent cache stampedes.


What If Redis Becomes the Bottleneck?
Problem
Initially, Redis reduces database load because most requests are served directly from cache.

But imagine our application grows:
- 10,000 users → Redis receives many requests.
- 100,000 users → Redis handles even more read/write operations.
- 1 million users → Redis might become overloaded.
Now almost every request goes through Redis.

Even though Redis is fast, a single Redis instance has limited CPU, memory, network bandwidth and processing capacity.

Our new bottleneck is Redis itself.
