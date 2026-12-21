Scaling Redis: Vertical Scaling, Horizontal Scaling, and the Hashing Problem
1. The Problem: One Redis Instance Is Not Enough
At the beginning, one Redis instance may be enough for our application.

But as traffic and data grow, a single instance can become a bottleneck because it has limited:
- RAM
- CPU
- Network bandwidth
- Read and write capacity
We need a way to distribute the data and workload across multiple Redis servers.
2. Vertical Scaling
Vertical scaling means increasing the resources of the existing Redis server.

For example:
- Increase RAM.
- Use a faster CPU.
- Use a machine with better network capacity.
Before:

Application ---> Redis (small server)

After:

Application ---> Redis (larger server)
Limitation
Vertical scaling has limits. A machine cannot grow forever, and a single Redis instance can still become a single point of failure.
3. Horizontal Scaling
Horizontal scaling means adding more Redis servers and distributing data across them.
                 Application
                      |
             Redis data routing
              /       |       \
             v        v        v
          Redis 0  Redis 1  Redis 2
Now each Redis node stores and handles only a portion of the total data.

This approach is also called sharding when data is partitioned across nodes.
4. First Attempt: Hashing with Modulo
Suppose we have three Redis nodes:
Redis 0
Redis 1
Redis 2
We can decide where a key should go using:
nodeIndex = hash(key) % 3;
The result will be:
- 0 → Redis 0
- 1 → Redis 1
- 2 → Redis 2
For a simple example, imagine the hash function gives these values:
Key	hash(key) % 3	Redis node
user:1	0	Redis 0
user:2	1	Redis 1
user:3	2	Redis 2
user:4	0	Redis 0
user:5	1	Redis 1
user:6	2	Redis 2
The important idea is that the same key always maps to the same node as long as the hash function and node count stay the same.
5. Problem: What Happens When We Add Another Redis Node?
Suppose we add Redis 3.

Previously:
nodeIndex = hash(key) % 3;
Now the calculation becomes:
nodeIndex = hash(key) % 4;
The result for many keys changes.

For example, if the hash value is 8:
8 % 3 = 2  -> Redis 2
8 % 4 = 0  -> Redis 0
The key now maps to a different node.

This means many existing keys may need to be moved or copied to their new nodes.
Why is this a problem?
- A large amount of data may need to move.
- Redis nodes and the network experience extra load during migration.
- Some requests may look for a key on the wrong node if routing information is not updated.
- Scaling becomes expensive when the dataset is very large.
This is the main limitation of simple modulo-based partitioning.
6. What Do We Need?
We want a hashing strategy where adding or removing a Redis node changes the location of only a relatively small portion of keys.

The solution is Consistent Hashing.

The next note explains how consistent hashing uses a ring to achieve this.