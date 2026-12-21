Consistent Hashing, Virtual Nodes, and Redis Cluster
1. Problem with Simple Modulo Hashing
With modulo hashing:
nodeIndex = hash(key) % numberOfNodes;
Suppose we initially have 4 Redis servers:
nodeIndex = hash(key) % 4;
When we add a fifth server, the calculation changes:
nodeIndex = hash(key) % 5;
Changing the divisor changes the destination for many keys. As a result, many keys may need to move to different servers.

We need a strategy that minimizes data movement when the number of nodes changes.
2. Solution: Consistent Hashing
Consistent hashing maps both Redis nodes and data keys onto the same fixed logical hash space, which is visualized as a ring.
Why do we use a large, fixed hash space?
A hash function converts an input string (such as a server ID or a data key) into a number in a fixed range.

For a simple example, imagine a hash space from 0 to 2^32 - 1:
0 ------------------------------------ 2^32 - 1
We can visualize the two ends as connected to form a circle:
                 0
             .-------.
          .-'         '-.
        .'               '.
       /                   \
      |                     |
       \                   /
        '.               .'
          '-._________.-'
             2^32 - 1
The important point is that the hash space is fixed and does not depend on the number of Redis servers.

We do not calculate hash(key) % numberOfServers in classic consistent hashing. Instead, we hash both server identities and data keys into this same fixed space.
How does it work?
Step 1: Place Redis nodes on the ring

Hash each Redis node's unique identity using the hash function:
hash("redis-A") -> position 20
hash("redis-B") -> position 50
hash("redis-C") -> position 80
These numbers are illustrative. In a real system, the hash function produces positions in a much larger range.

Step 2: Hash the data key

When a key arrives, hash it using the same hash function:
hash("user:101") -> position 35
Step 3: Find the responsible node

Starting at the key's position, move clockwise until reaching the first Redis node. That node is responsible for the key.
Clockwise order from position 35:

Key at 35 ---> Redis-B at 50 ---> Redis-C at 80 ---> Redis-A at 20
                 ^
                 |
            First node
Therefore:
user:101 -> Redis-B
The same key and the same ring configuration produce the same destination.
3. What Happens When We Add a New Redis Node?
This is the important part: how does the new server get its position on the ring?

Suppose the ring initially has these three Redis nodes:
hash("redis-A") -> 20
hash("redis-B") -> 50
hash("redis-C") -> 80
Now a new physical Redis server joins:
Redis-D
We use the same hash function to calculate its position from its unique identity:
hash("redis-D") -> 40
The new server is placed at position 40 on the existing ring.

We do not increase the hash space, change the hash function, or use the number of servers as the modulus.
Before adding Redis-D
                 Redis-A (20)
                      |
              .---------------.
           .-'                 '-.
          /                       \
         |                         |
         |                         | Redis-B (50)
         |                         |
          \                       /
           '-.                 .-'
              '---------------'
                 Redis-C (80)
After adding Redis-D at position 40
The new node is inserted between positions 20 and 50 when moving clockwise:
                         Redis-A (20)
                              |
                    .-------------------.
                 .-'                     '-.
               .'                           '.
              /                               \
             |                                 |
             |                          Redis-D (40)
             |                                 |
             |                          Redis-B (50)
              \                               /
               '.                           .'
                 '-.                     .-'
                    '-------------------'
                         Redis-C (80)
The diagram is conceptual and not drawn to scale.
Which keys need to move?
Before Redis-D joined:
hash("user:101") = 35

35 -> move clockwise -> Redis-B (50)

user:101 -> Redis-B
After Redis-D joined:
hash("user:101") = 35

35 -> move clockwise -> Redis-D (40)

user:101 -> Redis-D
So user:101 now belongs to Redis-D.

But there is one important detail: the hash ring changes the ownership decision; it does not physically move the data by itself.

Before Redis-D joined, the actual data for user:101 was stored on Redis-B. The distributed system must migrate that data to Redis-D.
Data migration: Redis-B to Redis-D
BEFORE:

Application
    |
    v
Redis-B
    |
    +-- user:101
    +-- other keys in its range


AFTER Redis-D joins:

Application
    |
    v
Redis-D
    |
    +-- user:101
    +-- keys transferred from Redis-B
The migration process, conceptually:
1. Calculate the new server's position on the ring.
2. Identify the key range that the new server takes ownership of.
3. Copy the affected keys from the old owner (Redis-B) to the new owner (Redis-D).
4. Coordinate routing and ownership updates so requests are handled correctly during migration.
5. Remove the old copies when it is safe to do so.
What happens to future requests?
Once the new ownership and migration are handled:
User requests user:101
          |
          v
Application hashes "user:101"
          |
          v
Hash position = 35
          |
          v
Move clockwise to first node
          |
          v
Redis-D (position 40)
          |
          v
Return user:101 data
Redis-D now serves future requests for that key.

Important: Only keys in the range that Redis-D takes over need to move. Keys whose responsible node has not changed remain on their existing servers.
Benefit
- Much less data movement compared with changing hash(key) % N.
- Easier to add or remove nodes.
- Existing key placement is mostly preserved.
Important: Consistent hashing reduces data movement; it does not guarantee that no data needs to move. The hash ring determines ownership, while the system's migration process moves the actual data.
4. Problem: Uneven Distribution
A basic ring can still distribute keys unevenly.

For example, one node might own a large section of the ring while another owns a small section.

This can cause:
- Uneven storage usage.
- Uneven request traffic.
- One node becoming overloaded.
We need a better distribution strategy.
5. Solution: Virtual Nodes (VNodes)
Instead of placing each physical Redis server at only one position, place it at multiple positions on the ring.

These positions are called virtual nodes (vnodes).

For example:
Physical Redis-A:
  redis-A-vnode-1
  redis-A-vnode-2
  redis-A-vnode-3

Physical Redis-B:
  redis-B-vnode-1
  redis-B-vnode-2
  redis-B-vnode-3

Physical Redis-C:
  redis-C-vnode-1
  redis-C-vnode-2
  redis-C-vnode-3
Each virtual node is hashed to a different position on the same ring. All virtual nodes belonging to one physical server map back to that physical server.

For example:
hash("redis-A-vnode-1") -> position 10
hash("redis-A-vnode-2") -> position 35
hash("redis-A-vnode-3") -> position 75
All three positions belong to physical Redis-A.
Why are virtual nodes useful?
- They improve the distribution of key ranges.
- They can make storage and request load more balanced across physical nodes.
- When a physical node is added or removed, its virtual-node ranges can be reassigned.
- They reduce the chance that one physical node receives a disproportionately large ring range.
A new physical server is assigned multiple virtual-node positions, calculated from its virtual-node identities. The ring ownership changes around those positions, and the corresponding data ranges can be migrated.
6. What Happens When a Node Is Removed?
Suppose Redis-B goes down or is intentionally removed.

Its virtual-node ranges are no longer served by Redis-B. Those ranges must be reassigned to other nodes according to the ring.

Keys in those ranges need to be recovered or migrated, depending on the system's replication and recovery setup.

Other key ranges can remain where they are.
7. Does Redis Cluster Use This Exact Ring Algorithm?
Redis Cluster uses a related but different partitioning mechanism: hash slots.
- Redis Cluster has 16,384 hash slots.
- A key is mapped to a slot using CRC16 and modulo 16,384.
- Each primary node owns a subset of the slots.
- When adding or removing nodes, slots can be reassigned between nodes.
The hash-slot calculation is:
slot = CRC16(key) % 16384;
Conceptually:
                  Redis Cluster
                        |
                 16,384 hash slots
                        |
           +------------+------------+
           |            |            |
           v            v            v
        Primary 0    Primary 1    Primary 2
        Some slots   Some slots   Some slots
For example, imagine four primary nodes with an illustrative equal distribution:
Node 0: slots     0 - 4095
Node 1: slots  4096 - 8191
Node 2: slots  8192 - 12287
Node 3: slots 12288 - 16383
If a new primary node joins, we do not change the 16,384-slot hash space or the key-to-slot calculation.

Instead, we move selected slots from existing primary nodes to the new node. The keys belonging to those slots move with them.

Redis Cluster supports live slot migration, with specific routing behavior while slots are being moved.

Important distinction: Redis Cluster does not use the classic consistent-hashing ring described in Sections 2–6. It uses a fixed number of hash slots. Both approaches aim to make partition reassignment manageable when the cluster changes, but their mechanisms are different.
8. Important Summary
Concept	Main idea
Vertical scaling	Increase resources of one Redis server
Horizontal scaling	Add Redis servers and distribute workload
Sharding	Split data across multiple nodes
Modulo hashing	Map keys using hash(key) % N
Fixed hash space	Keep the range of possible hash positions independent of the number of servers
Consistent hashing	Minimize key remapping when nodes change
Virtual nodes	Give each physical node multiple positions on the ring
Data migration	Move affected keys to their new owners
Redis Cluster	Distribute keys using 16,384 hash slots
Final Takeaway
Simple modulo hashing can remap many keys when the number of nodes changes because the modulus changes.

Consistent hashing uses a fixed hash space. It maps both servers and data keys into that same space. When a new server joins, we hash its unique identity to find its position on the existing ring.

The new server takes ownership of a portion of the ring. Keys in that affected range are reassigned and their actual data must be migrated from the previous owner. Other keys remain on their existing servers.

Virtual nodes give each physical server multiple positions on the ring, helping distribute key ranges more evenly.

Redis Cluster uses a different approach: it maps keys into 16,384 fixed hash slots and moves selected slots between primary nodes when rebalancing.