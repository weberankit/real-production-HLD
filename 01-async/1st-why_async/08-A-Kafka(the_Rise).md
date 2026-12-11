# Apache Kafka Explained with a Food-Delivery Example

## 1. First, Understand the Complete Picture

Imagine a food-delivery application like Zomato.

A rider's location changes every few seconds. Whenever it changes, the
backend publishes an event to Kafka.

For example:

-   Rider A is delivering Order 101 to User A.
-   Rider B is delivering Order 102 to User B.
-   Rider C is delivering Order 103 to User C.

Three independent services need to receive these updates:

1.  **Location Service:** Updates the database.
2.  **WebSocket Service:** Sends live location updates to customers.
3.  **Notification Service:** Handles notifications.

The architecture looks like this:

``` text
                  Rider Service
                    (Producer)
                        |
                        | Publish rider-update event
                        v
                 +-------------+
                 |    Kafka    |
                 |    Topic    |
                 +-------------+
                    /   |   \
                   /    |    \
                  v     v     v
           Location  WebSocket  Notification
           Consumer  Consumer   Consumer
               |        |          |
               v        v          v
            Database  Connected  External
                      clients    providers
```

Kafka does not directly send an event to one consumer and then another.

It stores events in a topic, and consumer groups independently read
those events.

------------------------------------------------------------------------

## 2. What Exactly Is a Topic?

A **topic is a named stream of related messages (events).**

Think of it as a category or a named folder where related events are
stored.

For example:

  Topic              What it stores
  ------------------ -------------------------------------
  `RIDER_UPDATES`    Rider location changes
  `ORDER_EVENTS`     Order created, cancelled, delivered
  `PAYMENT_EVENTS`   Payment success, failure
  `USER_EVENTS`      User registration, profile updates

Suppose Rider A's location changes.

The backend (Producer) publishes:

``` json
{
  "riderId": "rider-A",
  "latitude": 25.61,
  "longitude": 85.14
}
```

It publishes this event to:

``` text
Topic: RIDER_UPDATES
```

-   A topic is not a consumer.
-   A topic is not a partition.
-   A topic is not an individual message.
-   A topic is the named stream containing related records.

------------------------------------------------------------------------

## 3. What Is a Partition?

A topic can be divided into multiple partitions.

Suppose a topic called `RIDER_UPDATES` has four partitions:

``` text
Topic: RIDER_UPDATES

Partition 0: [messages...]
Partition 1: [messages...]
Partition 2: [messages...]
Partition 3: [messages...]
```

Each partition is an independent ordered log.

Why do we need partitions?

-   They allow Kafka to distribute messages.
-   They allow multiple consumers to process different partitions
    concurrently.
-   They provide ordering within each individual partition.

Kafka guarantees order within a partition, not across all partitions in
a topic.

The number of partitions is a design decision. Consider throughput,
parallelism, ordering requirements, key distribution, and operational
overhead.

### Does Kafka divide four messages equally among four partitions?

No. Partitions are not buckets that Kafka automatically fills equally.

The producer's partitioning strategy determines where records go. A
topic with four partitions can receive several messages in one partition
while another partition receives none.

------------------------------------------------------------------------

## 4. How Does Kafka Decide Which Partition Receives a Message?

This is where the concept of a **message key** becomes important.

When a producer sends a message, it can provide:

-   A topic
-   A key (optional)
-   A value (the actual message data)

For example:

``` js
{
  topic: "RIDER_UPDATES",
  key: "rider-A",
  value: {
    riderId: "rider-A",
    latitude: 25.61,
    longitude: 85.14
  }
}
```

Here:

-   `topic` tells Kafka where to store the event.
-   `key` helps Kafka decide which partition to use.
-   `value` contains the actual event data.

### How does it choose?

With the usual key-based partitioning strategy, the producer calculates
a hash of the key and maps it to a partition.

Conceptually:

``` text
partition = hash(key) % 4
```

Here, there are four partitions.

Let's imagine the result is:

``` text
hash("rider-A") % 4 = 1
```

So Kafka sends the message to Partition 1.

Now suppose Rider A's location changes again.

``` text
key = "rider-A"
```

The same key produces the same partition under the same partitioning
configuration.

Therefore:

``` text
Partition 1

Offset 0 -> Rider A location 1
Offset 1 -> Rider A location 2
Offset 2 -> Rider A location 3
Offset 3 -> Rider A location 4
```

This is how Kafka helps maintain ordering for a particular key.

### What about other riders?

Let's say there are four partitions.

For illustration, the partitioning results are:

  Rider     Selected partition
  --------- --------------------
  Rider A   Partition 1
  Rider B   Partition 3
  Rider C   Partition 0
  Rider D   Partition 2

The topic looks like this:

``` text
RIDER_UPDATES

Partition 0: Rider C's updates
Partition 1: Rider A's updates
Partition 2: Rider D's updates
Partition 3: Rider B's updates
```

Notice:

-   Rider A's messages stay together in Partition 1.
-   Rider B's messages stay together in Partition 3.
-   Different riders can be distributed across different partitions.

**Kafka does not guarantee an equal number of messages in every
partition.** The actual distribution depends on the keys and their hash
results.

Also, if messages are published without keys, partition selection
depends on the producer client's partitioning strategy. Do not assume
that four messages will automatically be divided one per partition.

------------------------------------------------------------------------

## 5. What If User A's Order Is Delivered by Rider A?

Suppose Rider A is delivering Order 101 to User A.

The events are:

``` text
Order 101 created
Rider A assigned
Rider A picked up food
Rider A reached restaurant
Rider A location changed
Rider A location changed
Order 101 delivered
```

Will all messages related to that particular order go to the same
partition?

**It depends on which key is chosen.**

This is an important system-design decision.

### Option A: Use `riderId` as the key

``` js
key: "rider-A"
```

All events with `rider-A` as their key go to the same partition,
assuming the partition count and partitioning configuration remain
stable.

This is useful when ordering is required for a particular rider.

For example, Rider A might be delivering multiple orders:

``` text
Partition 1

Rider A - Order 101 - Location 1
Rider A - Order 102 - Location 1
Rider A - Order 101 - Location 2
Rider A - Order 102 - Location 2
```

### Option B: Use `orderId` as the key

``` js
key: "order-101"
```

Now all events belonging to Order 101 go to the same partition, assuming
stable partitioning configuration.

``` text
Partition 2

Order 101 - Created
Order 101 - Rider assigned
Order 101 - Picked up
Order 101 - Delivered
```

This is useful when ordering is required for an individual order.

### Which one should be chosen?

  Requirement                                   Suitable key
  --------------------------------------------- --------------
  Maintain rider event ordering                 `riderId`
  Maintain order event ordering                 `orderId`
  Maintain payment event ordering per payment   `paymentId`

**Remember this rule:**

The key should represent the entity whose events need to be processed in
order.

One limitation: ordering is guaranteed within a partition, not across
different partitions. Also, if the partition count changes,
key-to-partition mapping can change.

------------------------------------------------------------------------

## 6. How Do Consumer Groups Know About Partitions?

First, understand three things:

-   A producer writes messages.
-   Kafka stores messages in partitions.
-   Consumers read messages from partitions.

Consumers do not need to know beforehand that Rider A belongs to
Partition 1.

They subscribe to a topic and join a consumer group. Kafka manages
partition assignments for them.

Suppose the topic has four partitions:

``` text
Topic: RIDER_UPDATES

P0
P1
P2
P3
```

Now create a consumer group:

``` text
Consumer Group: location-service
```

Inside this group, start two consumer instances:

``` text
Consumer 1
Consumer 2
```

Kafka's group coordination and partition assignment mechanism
distributes the four partitions between these two consumers.

For example:

``` text
Topic: RIDER_UPDATES
Consumer Group: location-service

Partition 0 ------------> Consumer 1
Partition 1 ------------> Consumer 1
Partition 2 ------------> Consumer 2
Partition 3 ------------> Consumer 2
```

This is one possible assignment, not a guaranteed assignment order.

Kafka knows:

1.  Which topic the consumers subscribed to.
2.  Which consumer group they belong to.
3.  How many partitions exist.
4.  Which consumers are currently members of that group.

Using this information, Kafka assigns partitions to consumers.

The consumer then fetches messages from its assigned partitions.

### Who manages this assignment?

Kafka has a group coordination mechanism.

When consumers join a group, the group coordinator manages membership
and coordinates partition assignment and rebalancing.

When a consumer joins, leaves, or fails, Kafka can perform a
**rebalance**.

A rebalance means Kafka redistributes partition assignments among the
available consumers.

Consumers do not need to be manually told which partition to read.

------------------------------------------------------------------------

## 7. What If There Are Multiple Consumer Groups?

This is one of Kafka's most powerful features.

In a food-delivery application, three services need the same
rider-location events:

-   Location Service
-   WebSocket Service
-   Notification Service

Should all three services be put in the same consumer group?

No, not if each service needs to process every event independently.

Instead, create three consumer groups.

``` text
                      Topic: RIDER_UPDATES
                              |
              +---------------+----------------+
              |               |                |
              v               v                v
        Group: location  Group: websocket  Group: notifications
              |               |                |
          Consumers       Consumers        Consumers
              |               |                |
              v               v                v
           Database      Connected clients  External services
```

Here is the most important distinction:

  -----------------------------------------------------------------------
  Same consumer group                 Different consumer groups
  ----------------------------------- -----------------------------------
  Share partitions                    Independently read partitions

  Share workload                      Each gets its own view of the event
                                      stream

  A partition is assigned to at most  Each group has its own partition
  one group member at a time          assignments

  Used for scaling one service        Used for different services
  -----------------------------------------------------------------------

For example, when Rider A's location changes:

-   Location Service reads the event and updates the database.
-   WebSocket Service reads the same event and sends it to User A.
-   Notification Service independently reads the same event and performs
    its work.

One service does not steal messages from another service.

This is possible because Kafka retains the records and each consumer
group maintains its own progress (offsets).

------------------------------------------------------------------------

## 8. Four Messages: A Complete Partition Example

Suppose the producer sends these four messages:

``` text
Message 1: Rider A location updated
Message 2: Rider B location updated
Message 3: Rider A location updated
Message 4: Rider C location updated
```

There are four partitions, and the producer uses `riderId` as the key.

For illustration, assume the partitioning results are:

  Message   Key       Partition
  --------- --------- -----------
  M1        Rider A   P1
  M2        Rider B   P3
  M3        Rider A   P1
  M4        Rider C   P0

The result:

``` text
Topic: RIDER_UPDATES

P0: [M4: Rider C]

P1: [M1: Rider A] [M3: Rider A]

P2: []

P3: [M2: Rider B]
```

Notice:

-   Four messages were sent.
-   Kafka did not necessarily distribute one message to each partition.
-   Rider A's two messages went to the same partition.
-   Partition 2 received nothing.

This is completely normal.

**Partitions are not buckets that Kafka fills equally. They are
independent logs, and the producer's partitioning strategy determines
where records go.**

------------------------------------------------------------------------

## 9. Can One Consumer Read Multiple Partitions?

Yes!

Suppose there are four partitions but only one consumer in a group.

``` text
Consumer Group: location-service

Consumer 1:
  P0
  P1
  P2
  P3
```

One consumer can read all four partitions.

Now suppose there are four consumers:

``` text
Consumer 1 -> P0
Consumer 2 -> P1
Consumer 3 -> P2
Consumer 4 -> P3
```

They can process records from separate partitions concurrently.

What if six consumers are created?

``` text
P0 -> Consumer 1
P1 -> Consumer 2
P2 -> Consumer 3
P3 -> Consumer 4

Consumer 5 -> Idle
Consumer 6 -> Idle
```

For a single topic, a partition can be assigned to at most one consumer
within the same group at a time.

Therefore:

**Maximum active partition-level parallelism = number of partitions.**

This is why partition count matters when designing a high-throughput
system.

------------------------------------------------------------------------

## 10. What Is an Offset?

Imagine Partition 1 contains these messages:

``` text
Partition 1

Offset 0 -> Rider A location 1
Offset 1 -> Rider A location 2
Offset 2 -> Rider A location 3
Offset 3 -> Rider A location 4
Offset 4 -> Rider A location 5
```

An offset is simply the position of a record within its partition.

Suppose the consumer has successfully processed records up to offset 2.

Its progress is tracked through committed offsets.

If the consumer crashes and restarts, it can resume based on its
committed offset, rather than starting from the beginning every time.

Important details:

-   Offsets belong to individual partitions, not to the entire topic.
-   Each consumer group tracks its own offsets.
-   Offset commits and actual business processing must be designed
    carefully.

For example:

``` text
location-service:
  Partition 0 -> offset 100
  Partition 1 -> offset 250

websocket-service:
  Partition 0 -> offset 90
  Partition 1 -> offset 220
```

Both groups can be at different positions because they process events
independently.

------------------------------------------------------------------------

## 11. What Happens to Messages After a Consumer Reads Them?

This is another important difference between Kafka and a traditional
queue.

In Kafka, reading a message does not automatically delete it.

Suppose:

``` text
Partition 1:

[M1] [M2] [M3] [M4] [M5]
```

The Location Service reads M1, M2, and M3.

The WebSocket Service can still read M1, M2, and M3 independently.

Kafka retains records according to the topic's retention configuration.

For example, if retention is configured for seven days, Kafka can retain
records for that period even if consumers have already read them.

This gives Kafka another useful capability: **Replay**.

Suppose the Notification Service has a bug and older events need to be
processed again.

Its consumer group's offsets can be reset to replay retained records.

The producer does not need to publish all those events again.

------------------------------------------------------------------------

## 12. What Are Brokers? Where Does Kafka Actually Store Everything?

So far, we have discussed topics and partitions. But where are they
physically stored?

Kafka runs on servers called **brokers**.

Think of brokers as the machines that store and serve Kafka data.

``` text
Kafka Cluster

+-------------+  +-------------+  +-------------+
|  Broker 1   |  |  Broker 2   |  |  Broker 3   |
|             |  |             |  |             |
| Partitions  |  | Partitions  |  | Partitions  |
+-------------+  +-------------+  +-------------+
```

A topic's partitions are distributed across brokers.

For example:

``` text
Kafka Cluster

Broker 1:
  Partition 0 (Leader)
  Partition 1 (Replica)

Broker 2:
  Partition 1 (Leader)
  Partition 2 (Replica)

Broker 3:
  Partition 2 (Leader)
  Partition 0 (Replica)
```

This is an illustrative replication arrangement.

Replication helps protect against broker failures.

A partition has a leader replica that handles normal reads and writes,
with follower replicas maintaining copies.

So the concepts are:

  Concept          Meaning
  ---------------- -----------------------------------------
  Kafka Cluster    Collection of Kafka brokers
  Broker           A Kafka server
  Topic            Named stream of events
  Partition        An ordered log inside a topic
  Producer         Writes events
  Consumer         Reads events
  Consumer Group   Consumers sharing partition assignments
  Key              Helps select a partition
  Offset           Record position within a partition

------------------------------------------------------------------------

## 13. A Few More Important Kafka Concepts

### 13.1 Consumer Lag

Suppose Kafka receives 1,000 messages per second, but the consumer
processes only 500.

The consumer starts falling behind.

The difference between the latest available records and the consumer's
processing progress is called **consumer lag**.

Possible solutions:

-   Add consumers if there are unassigned partitions.
-   Optimize slow processing.
-   Increase partitions if appropriate.
-   Improve the downstream database or external service.

Adding consumers alone will not solve a hot partition where one key
generates most of the traffic.

### 13.2 Idempotency

Suppose:

1.  Consumer receives an order event.
2.  Database update succeeds.
3.  Consumer crashes before committing the offset.
4.  Consumer restarts.
5.  The same event gets processed again.

Now the database operation might happen twice.

**Idempotency** means designing an operation so repeating it does not
create an unintended duplicate effect.

For example, use an event ID to identify already-processed events.

### 13.3 Dead Letter Topic (DLT)

Suppose a consumer receives an invalid event.

The consumer tries processing it and retries a few times, but it still
fails.

It can send that event to a **Dead Letter Topic** for investigation and
later reprocessing.

``` text
Kafka record
     |
     v
Consumer processing
     |
     +---- Success ----> Continue
     |
     +---- Failure ----> Retry (bounded policy)
                              |
                        Still failing?
                              |
                              v
                        Dead Letter Topic
```

### 13.4 Replication

Replication maintains additional copies of partitions across brokers.

It helps protect data availability when a broker fails, depending on the
replication factor, in-sync replicas, and producer acknowledgment
configuration.

Replication is about fault tolerance; partitions are also used for
distributing workload and parallel processing.

### 13.5 Hot Partitions and Partition Skew

A topic may have multiple partitions, but traffic may not be evenly
distributed.

Example:

``` text
Partition 0: 10,000 records
Partition 1: 12,000 records
Partition 2: 900,000 records  <-- Hot partition
```

This can happen when one key produces far more traffic than other keys.

Adding consumers alone will not split one partition's workload among
multiple consumers in the same group.

Possible remedies include revisiting the key strategy, splitting
high-volume workloads where ordering requirements permit it, or
separating exceptional traffic.

------------------------------------------------------------------------

## 14. Kafka vs SQS: A Quick Comparison

  -----------------------------------------------------------------------
  Area                    Kafka                   AWS SQS
  ----------------------- ----------------------- -----------------------
  Primary model           Distributed event       Managed message queue
                          streaming               

  Data organization       Topics and partitions   Queues

  Independent consumers   Multiple consumer       Commonly separate
                          groups                  queues, often with SNS
                                                  fan-out

  Replay                  Read retained records   Not a general-purpose
                          again using offsets     retained event log;
                                                  messages are removed
                                                  after successful
                                                  consumption

  Scaling model           Partition and           Managed queue service
                          consumer-group based    

  Operations              More infrastructure and AWS manages the queue
                          tuning to manage when   infrastructure
                          self-hosted             

  Good fit                Event streams, replay,  Decoupling services
                          high-throughput         with managed queue
                          processing              semantics
  -----------------------------------------------------------------------

**Decision:** Choose based on throughput, replay requirements, fan-out
design, ordering needs, operational capacity, and cost---not popularity.

------------------------------------------------------------------------

## 15. End-to-End Architecture

Putting all the concepts together:

``` text
                   Rider Service
                     (Producer)
                         |
                         | Publish event
                         | key = riderId
                         v
                +-------------------+
                | Kafka Topic       |
                | RIDER_UPDATES     |
                +-------------------+
                   |       |       |
              Partition 0  1       2
                   |       |       |
           +-------+-------+-------+--------+
           |               |                |
           v               v                v
    Location Group   WebSocket Group  Notification Group
           |               |                |
       Consumers        Consumers         Consumers
           |               |                |
           v               v                v
       Database       Connected clients  External providers
```

Each group consumes independently. Within a group, consumers share the
topic's partitions.

The producer does not need to know how every downstream service performs
its work.

------------------------------------------------------------------------

## 16. Key Takeaways

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  Kafka                               A distributed event-streaming
                                      platform

  Topic                               A named stream or category of
                                      records

  Partition                           An ordered, append-only log within
                                      a topic

  Key                                 Helps determine which partition
                                      receives a record

  Ordering                            Guaranteed within a partition, not
                                      across the whole topic

  Consumer                            Reads records from Kafka

  Consumer Group                      Consumers that share partition
                                      assignments

  Different Consumer Groups           Independently consume the same
                                      topic

  Parallelism                         Within a group, active
                                      partition-level parallelism is
                                      limited by the number of partitions

  Offset                              Tracks a consumer's position in a
                                      partition

  Consumer Lag                        Indicates how far a consumer group
                                      is behind

  Idempotency                         Helps make repeated processing safe

  Replication                         Helps protect against broker
                                      failures

  Hot Partition                       Occurs when traffic is unevenly
                                      distributed across partitions
  -----------------------------------------------------------------------

### The Five Things to Remember

1.  **Topic** = Where related events are stored.
2.  **Partition** = An ordered log that allows parallel processing.
3.  **Key** = Helps decide which partition receives a message.
4.  **Consumer Group** = Multiple consumers sharing the workload.
5.  **Different Consumer Groups** = Different services independently
    reading the same events.

The key relationship to remember is:

``` text
Key -> Partition -> Consumer Group -> Offset
```

Once this relationship is clear, Kafka becomes much easier to
understand.
