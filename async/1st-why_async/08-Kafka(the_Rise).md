## The Original Problem: Slow Message Processing

Whenever a rider's location changes, the system may need to:

- Update the rider's location in the database.
- Emit a WebSocket event so connected clients receive the update.
- Run email- or model-related processing.
- Trigger third-party notification services.

These operations may depend on databases or external services and can take time.

If one worker performs every operation for every message:

- Each message takes longer to process.
- The worker's throughput decreases.
- Similar processing logic may be repeated across workers.
- As incoming traffic grows, processing may fall behind and the backlog may increase.

**Tightly coupled processing**

```text
Rider location update
        |
        v
      Worker
        |
        +--> Update database
        +--> Emit WebSocket event
        +--> Email/model processing
        +--> Third-party notifications
```

> **Core problem:** One worker must finish several different operations before it can finish processing the message.

---

## 2. Why Introduce Kafka?

One possible approach is to use a message queue such as AWS SQS. SQS can be a good choice, especially when a managed queue is sufficient. Fan-out can also be built with services such as SNS and separate SQS queues.

Kafka is useful when the design needs a distributed event-streaming platform with features such as:

- Topics and partitions.
- Consumer groups.
- Independent consumers that can read the same event stream.
- Retention that allows consumers to read events later or replay them, subject to the configured retention policy.
- High-throughput, partition-based processing.

Kafka introduces infrastructure and operational work: deployment, monitoring, configuration, capacity planning, and maintenance. It is not automatically better than SQS. Choose it when its streaming and replay capabilities justify the additional complexity.

**Architecture after introducing Kafka**

```text
                 Rider Service
                   (Producer)
                       |
                       | Publish rider-update event
                       v
                +-------------+
                |    Kafka    |
                |   Topic     |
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

The producer publishes an event. Independent consumer groups process that event for their own purposes.

This decouples the producer from downstream processing. Each consumer group can scale and fail independently, subject to Kafka and application configuration.

---

## 3. Kafka's Core Concepts

### 3.1 Topic

A topic is a named stream or category of records.

For example:

```text
Topic: RIDER_UPDATES
```

The rider service publishes location-update events to this topic. Consumers subscribe to the topic to read its records.

Think of a topic as a named stream of related events.

### 3.2 Partition

A partition is an ordered, append-only sequence of records within a topic.

A topic can be split into multiple partitions:

```text
                 Topic: RIDER_UPDATES
          +-------------------------------+
          | Partition 0                   |
          +-------------------------------+
          | Partition 1                   |
          +-------------------------------+
          | Partition 2                   |
          +-------------------------------+
```

Partitions are important because they:

- Allow a topic's workload to be distributed.
- Enable consumers in the same consumer group to process different partitions concurrently.
- Provide ordering within each individual partition.

Kafka guarantees order within a partition, not across all partitions in a topic.

The number of partitions is a design decision. Consider throughput, parallelism, ordering requirements, key distribution, and operational overhead.

### 3.3 Consumer

A consumer is an application process that reads records from Kafka.

For example, a location consumer reads rider updates and writes the latest location to the database.

### 3.4 Consumer group

A consumer group is a group of consumers that work together to read a topic.

Within one group:

- Kafka assigns partitions among the group's consumers.
- Each partition is assigned to at most one consumer in that group at a time.
- Consumers share the work of reading the topic.

Different consumer groups can independently read the same topic. This allows different services to process the same events for different purposes.

---

## 4. Publishing a Message: How Does Kafka Choose a Partition?

A producer can:

1. Explicitly choose a partition.
2. Provide a key and let the producer's partitioning logic select a partition.
3. Publish without a key, in which case behavior depends on the producer client and its configuration.

For rider updates, `riderId` is a useful key when updates for the same rider need to be processed in partition order.

**Example event**

```json
{
  "topic": "RIDER_UPDATES",
  "key": "rider-123",
  "value": {
    "riderId": "rider-123",
    "latitude": 26.12,
    "longitude": 85.45
  }
}
```

The key is used by the producer's partitioning logic to choose a destination partition.

With the usual key-based partitioning strategy, records with the same key are routed to the same partition while the partition count and partitioning configuration remain stable.

**Example: key-based routing**

```text
Rider update
key = rider-123
       |
       v
 Partitioning logic
       |
       v
+-------------+-------------+-------------+
| Partition 0 | Partition 1 | Partition 2 |
+-------------+-------------+-------------+
                    |
                    v
              Record stored
```

> **Important:** A key does not send a message to every partition. It helps determine the one partition that receives the record.

**Why does this matter for ordering?**

Suppose updates for `rider-123` are routed to Partition 1:

```text
Partition 1:
[rider-123: location-1]
[rider-123: location-2]
[rider-123: location-3]
```

Kafka preserves the order of records within that partition. It does not provide a total ordering across different partitions.

Changing the partition count or partitioning strategy can change the partition selected for a key. If strict per-key ordering is important, account for that when changing the partitioning setup.

---

## 5. Partition Distribution: Avoiding a Bottleneck

Imagine a topic has three partitions, but the producer explicitly sends every record to Partition 1.

```text
Topic: RIDER_UPDATES

Partition 0: [                         ]
Partition 1: [msg-1][msg-2][msg-3][msg-4][msg-5] ...
Partition 2: [                         ]
```

Even though the topic has multiple partitions, only one is receiving records. Partition 1 becomes a bottleneck while the other partitions remain underused.

**Better approach: choose a suitable partitioning strategy**

For rider updates, using `riderId` as a key can distribute different riders across partitions while keeping records for a given rider together.

```text
RIDER_UPDATES

Partition 0: [rider-A][rider-D][rider-G] ...
Partition 1: [rider-B][rider-E][rider-H] ...
Partition 2: [rider-C][rider-F][rider-I] ...
```

This is an illustration only. Actual key-to-partition mapping is determined by the partitioning strategy and configuration.

> **Important distinction:** A good key can distribute many different riders, but it does not split one rider's records across partitions. A very high-volume key can therefore create a hot partition.

---

## 6. How Consumers Receive and Share Partitions

A consumer subscribes to a topic and joins a consumer group. Kafka assigns the topic's partitions to members of that group.

### Case A: One consumer in a group

Suppose the topic has three partitions and the group has one consumer:

```text
Topic: RIDER_UPDATES

Partition 0 ----+
Partition 1 ----+----> Consumer 1 (Group: location-service)
Partition 2 ----+
```

One consumer can be assigned all three partitions.

This works, but that one consumer is responsible for processing records from all its assigned partitions. If it is slow, consumer lag can grow.

### Case B: Three consumers in the same group

Now add two more consumers:

```text
Topic: RIDER_UPDATES
Consumer Group: location-service

Partition 0 ----------------> Consumer 1
Partition 1 ----------------> Consumer 2
Partition 2 ----------------> Consumer 3
```

Kafka can assign one partition to each consumer, allowing independent partitions to be processed concurrently.

When group membership changes, Kafka may perform a rebalance to redistribute partition assignments.

### Parallelism limit

For a topic with three partitions:

- At most three consumers in one group can actively receive a partition assignment for that topic at the same time.
- Additional consumers in that group may remain idle for that topic.
- Adding consumers beyond the partition count does not increase that group's partition-level parallelism.

This is why partition count matters when planning consumer parallelism.

---

## 7. Multiple Consumer Groups: Independent Processing

Suppose several services need the same rider-update event, but each service has a different responsibility:

- `location-service`: process location changes and persist them.
- `websocket-service`: publish updates to connected clients.
- `email-model-service`: run its own email/model workflow.
- `notification-service`: call third-party notification providers.

These services should use separate consumer groups when each needs to receive and process the topic's events independently.

**Architecture**

```text
                     Topic: RIDER_UPDATES
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
       Group: location   Group: websocket  Group: notifications
             |                |                |
        Consumer(s)      Consumer(s)      Consumer(s)
             |                |                |
             v                v                v
         Database       Connected clients  External services
```

Each consumer group tracks its own progress through the topic.

**Key distinction:**

- Consumers in the **same group** share partition assignments and workload.
- **Different groups** independently consume the same topic. One group does not take records away from another group.

This lets downstream services scale and manage their processing separately.

---

## 8. Partition Assignment: Three Scenarios

Assume `RIDER_UPDATES` has three partitions: 0, 1, and 2.

### Scenario A: One consumer in a group

```text
Group: location-service

Consumer 1 <-- Partition 0
           <-- Partition 1
           <-- Partition 2
```

One consumer can be assigned all three partitions.

### Scenario B: Three consumers in the same group

```text
Group: location-service

Consumer 1 <-- Partition 0
Consumer 2 <-- Partition 1
Consumer 3 <-- Partition 2
```

The consumers share the partitions and can process them concurrently.

### Scenario C: A different consumer group

```text
Group: websocket-service

Consumer W1 <-- Partition 0
            <-- Partition 1
            <-- Partition 2
```

This group independently reads the topic. It does not steal or remove records from `location-service`.

---

## 9. What Happens When a Consumer Is Slow?

Suppose all three partitions are assigned to one consumer, and the consumer calls a slow external service for each record.

```text
Partition 0 ----+
Partition 1 ----+----> Consumer 1 (slow) ----> Lag grows
Partition 2 ----+
```

Kafka can retain records while the consumer is behind, subject to the topic's retention policy. Kafka does not automatically make the consumer's application processing faster.

If records arrive faster than the consumer can process them, the gap between available records and the consumer's progress grows. This is called consumer lag.

**What can help?**

- Add consumers to the same group, if there are unassigned partitions available.
- Increase the partition count when justified by throughput and ordering requirements.
- Optimize slow application processing.
- Avoid blocking work where it is not necessary.
- Scale downstream dependencies as well; otherwise, the bottleneck may simply move.

Adding consumers helps only when the partitions and workload allow more parallel processing.

---

## 10. Important Production Concepts

The earlier sections explain the basic architecture. These additional concepts help make a Kafka-based system reliable in production.

### 10.1 Offsets

An offset is a record's position within a partition. Each partition has its own sequence of offsets.

```text
Partition 0:

Offset:  0       1       2       3       4
       [msg]   [msg]   [msg]   [msg]   [msg]
                               ^
                       Consumer position
```

A consumer uses offsets to track its progress through a partition. Committing offsets allows it to resume from a saved position after restarting.

Offset commits and actual business processing must be designed carefully. A committed offset does not, by itself, prove that a database update happened exactly once.

### 10.2 Consumer lag

Consumer lag describes how far a consumer group is behind the latest records available in a partition.

A growing lag can indicate that:

- Incoming records are arriving faster than they are processed.
- Processing is slow.
- A consumer is unavailable.
- A partition has an uneven workload.

Monitoring lag helps identify consumers that are not keeping up.

### 10.3 Delivery semantics

Common delivery-semantics terms are:

- **At-most-once:** A record is processed zero or one time; a failure can result in lost processing.
- **At-least-once:** A record is processed one or more times; retries can cause duplicates.
- **Exactly-once:** Kafka supports exactly-once processing capabilities for specific Kafka read-process-write workflows when configured correctly. This does not automatically make arbitrary external database or API side effects exactly once.

### 10.4 Idempotency

An operation is idempotent when repeating it has the same intended effect as performing it once.

Why is this useful?

1. Consumer receives an event.
2. Database update succeeds.
3. Consumer crashes before committing its offset.
4. Event is delivered again.
5. The database operation may run again.

A robust application uses idempotent processing or deduplication where duplicate effects would be harmful.

### 10.5 Replication

Kafka can replicate partitions across brokers.

Replication helps keep data available if a broker fails, depending on the replication factor, in-sync replicas, and producer acknowledgment configuration.

Replication is about fault tolerance; partitions are also used for distributing workload and parallel processing.

### 10.6 Retries and Dead Letter Queues

A consumer may fail to process a record because of a temporary dependency failure or invalid data.

A common application-level approach is:

```text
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

A Dead Letter Topic (DLT) can hold records that could not be processed after the retry policy. It requires an explicit design for retry limits, error metadata, monitoring, and reprocessing.

### 10.7 Hot partitions and partition skew

A topic may have multiple partitions, but traffic may not be evenly distributed.

Example:

```text
Partition 0: 10,000 records
Partition 1: 12,000 records
Partition 2: 900,000 records  <-- Hot partition
```

This can happen when one key produces far more traffic than other keys.

Adding consumers alone will not split one partition's workload among multiple consumers in the same group. Possible remedies include revisiting the key strategy, splitting high-volume workloads where ordering requirements permit it, or separating exceptional traffic.

---

## 11. Kafka vs SQS: A Quick Comparison

| Area | Kafka | AWS SQS |
| --- | --- | --- |
| **Primary model** | Distributed event streaming | Managed message queue |
| **Data organization** | Topics and partitions | Queues |
| **Independent consumers** | Multiple consumer groups | Commonly separate queues, often with SNS fan-out |
| **Replay** | Read retained records again using offsets | Not a general-purpose retained event log; messages are removed after successful consumption |
| **Scaling model** | Partition and consumer-group based | Managed queue service |
| **Operations** | More infrastructure and tuning to manage when self-hosted | AWS manages the queue infrastructure |
| **Good fit** | Event streams, replay, high-throughput processing | Decoupling services with managed queue semantics |

> **Decision:** Choose based on throughput, replay requirements, fan-out design, ordering needs, operational capacity, and cost, not popularity.

---

## 12. End-to-End Architecture

Putting the concepts together:

```text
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

Each group consumes independently. Within a group, consumers share the topic's partitions.

The producer does not need to know how every downstream service performs its work.

---

## 13. Key Takeaways

- **Kafka:** A distributed event-streaming platform.
- **Topic:** A named stream or category of records.
- **Partition:** An ordered, append-only log within a topic.
- **Key:** Helps determine which partition receives a record.
- **Ordering:** Guaranteed within a partition, not across the whole topic.
- **Consumer:** Reads records from Kafka.
- **Consumer group:** Consumers that share partition assignments.
- **Different consumer groups:** Independently consume the same topic.
- **Parallelism:** Within a group, active partition-level parallelism is limited by the number of partitions.
- **Offset:** Tracks a consumer's position in a partition.
- **Consumer lag:** Indicates how far a consumer group is behind.
- **Idempotency:** Helps make repeated processing safe.
- **Replication:** Helps protect against broker failures.
- **Hot partition:** Occurs when traffic is unevenly distributed across partitions.
- **Kafka vs SQS:** Choose according to system requirements and operational trade-offs.