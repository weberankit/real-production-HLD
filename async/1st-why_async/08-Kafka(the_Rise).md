In the previous problem ----
The original problem: slow message processing and repeated logic across workers
Whenever a rider's location changes, our system may need to perform several operations:
- Update and store the rider's location in the database.
- Emit a WebSocket event so connected clients can receive the update.
- Run the email/model-related processing.
- Trigger third-party notification services.
These operations can take time, especially when they depend on external services. If one worker has to perform all of these tasks for every message, its processing time increases and throughput decreases.

We also end up repeating similar processing logic across workers, which makes the system harder to maintain. As incoming messages increase, processing can fall behind and the backlog can grow.
Sketch: tightly coupled processing
Rider location update
        |
        v
     Worker
        |
        +--> Update database
        +--> WebSocket event
        +--> Email/model processing
        +--> Third-party notifications

Worker must finish multiple operations for each message.
2. Why introduce Kafka?
We could build an event-distribution architecture using AWS SQS too. However, for this design, we would need to build and manage more of the distribution and event-streaming behavior ourselves or combine services to achieve it.

Kafka provides an event-streaming platform with concepts such as topics, partitions, consumer groups, and offsets. These help us distribute events to independent consumers and scale processing separately.

Kafka can also be operationally expensive: it requires infrastructure, monitoring, configuration, and maintenance. We choose it when its capabilities and scale justify that complexity—not simply because it is always better than SQS.
Solution direction
Introduce Kafka between the producer and the downstream processing services. The producer publishes an event once; independent consumer groups can process that event for their own purposes.
Rider Service (producer)
        |
        v
      Kafka
        |
        +--> Location/DB consumer
        +--> WebSocket consumer
        +--> Email/model consumer
        +--> Notification consumer
This decouples the producer from the downstream work. Consumers can scale and fail independently, subject to Kafka and application configuration.
3. Kafka basics: Topic, Consumer Group, and Partitions
Topic
A topic is a named stream/category of records. For example, we can create a topic for rider location updates:
Topic: RIDER_UPDATES
The rider service publishes location-update events to this topic. Consumers subscribe to the topic to receive records.
Consumer group
A consumer group is a group of consumers that work together to consume a topic. Within one group, Kafka assigns partitions among its consumers so they share the work.

Different consumer groups can independently read the same topic. This is how different downstream services can each receive the rider-update events without competing with one another.
Partition
A topic can be divided into multiple partitions. A partition is an ordered, append-only sequence of records. Kafka stores and reads records within each partition in order.

Partitions allow a topic's workload to be distributed across consumers in a consumer group and can increase parallel processing capacity.
Sketch: a topic with three partitions
                 Topic: RIDER_UPDATES
              +------------------------+
Producer --->  | Partition 0           |
              +------------------------+
              | Partition 1           |
              +------------------------+
              | Partition 2           |
              +------------------------+
A topic can have many partitions. The number of partitions is a design decision based on throughput, parallelism, ordering needs, and operational considerations.
4. Publishing a message: which partition does it go to?
When a producer sends a record, it can specify a partition directly or use a key so the producer's partitioning logic chooses a partition. If no key is supplied, the producer's partitioning behavior depends on its configuration and client implementation.

For rider updates, we may use riderId as the message key. This helps keep updates for the same rider routed to the same partition (with the usual caveat that changing the partition count or partitioning strategy can change key-to-partition mapping).
Example event
{
  "topic": "RIDER_UPDATES",
  "key": "rider-123",
  "value": {
    "riderId": "rider-123",
    "latitude": 26.12,
    "longitude": 85.45
  }
}
The key is useful because Kafka's key-based partitioning typically sends records with the same key to the same partition. This preserves their order within that partition, which is useful when location updates for the same rider must be processed in order.
Sketch: key-based routing
Rider update (key = rider-123)
              |
              v
       Partitioning logic
              |
       +------+-------+------+
       |              |      |
   Partition 0   Partition 1  Partition 2
       |              |      |
       +------ record routed to one partition
A key does not mean that a message is sent to every partition. It is used to determine the destination partition under the configured partitioning strategy.

5. Problem: all messages are sent to one partition
Suppose a topic has three partitions, but our producer explicitly sends every rider update to Partition 1.
Topic: RIDER_UPDATES

Partition 0: [                         ]
Partition 1: [msg-1][msg-2][msg-3][msg-4][msg-5] ...
Partition 2: [                         ]
Even though the topic has multiple partitions, we are not using them. Partition 1 becomes the bottleneck, and the other partitions remain idle.
Solution: distribute records across partitions
Instead of hardcoding every message to Partition 1, use a suitable partitioning strategy. For rider events, a key such as riderId is often a good choice:
key = riderId
Kafka's key-based partitioning can distribute different riders across partitions while routing updates for a given key consistently to a partition.
RIDER_UPDATES

Partition 0: [rider-A][rider-D][rider-G] ...
Partition 1: [rider-B][rider-E][rider-H] ...
Partition 2: [rider-C][rider-F][rider-I] ...
The exact mapping is determined by the key and partitioning configuration; the illustration is only an example.
6. Consumers subscribe using a topic and consumer group
A consumer subscribes to a topic and joins a consumer group. Kafka assigns partitions of that topic to the group members.

For example, our location-update processing may use:
Topic: RIDER_UPDATES
Consumer group: location-service
The consumer group receives the topic's records by consuming its assigned partitions.
One consumer in a group
If a topic has three partitions and only one consumer in a group, that consumer can be assigned all three partitions:
Topic: RIDER_UPDATES
+-------------+-------------+-------------+
| Partition 0 | Partition 1| Partition 2|
+-------------+-------------+-------------+
       \             |             /
        \            |            /
         +-----------+-----------+
                     |
             Consumer (Group A)
             reads all 3 partitions
This works, but the consumer is the only processing member in that group. If it is slow, processing across all its assigned partitions can fall behind.
7. Problem: one slow consumer is processing multiple partitions
Imagine all three partitions are assigned to one consumer. The consumer processes records, but its work is slow—for example, it calls a slow external service.
Partition 0 ----+
Partition 1 ----+----> Consumer 1 (slow) ----> Backlog grows
Partition 2 ----+
Kafka can store records while the consumer is behind, but it does not make the consumer's application work faster. If records arrive faster than the consumer can process them, lag/backlog increases.
Solution: add consumers within the same consumer group
If the topic has multiple partitions, we can add consumers to the same consumer group. Kafka rebalances and assigns partitions among the group members, allowing independent partitions to be processed concurrently.

For three partitions and three consumers in the same group, a typical assignment is one partition per consumer:
Topic: RIDER_UPDATES                 Consumer Group: location-service

Partition 0 -----------------------> Consumer 1
Partition 1 -----------------------> Consumer 2
Partition 2 -----------------------> Consumer 3
This can improve parallel processing when the workload can be processed independently across partitions.

Important: Parallelism within a consumer group is limited by the number of partitions. If there are three partitions, at most three consumers in that group can actively receive a partition assignment for this topic at a time. Extra consumers may remain idle.
8. Consumer groups let different services receive the same event independently
We may have multiple downstream services that all need rider updates, but for different purposes:
- location-service: persist/process location changes.
- websocket-service: publish updates to connected clients.
- email-model-service: run its own email/model workflow.
- notification-service: call third-party notification providers.
These should be separate consumer groups when each service needs to receive its own copy of the topic's events.
Sketch: multiple consumer groups
                         Topic: RIDER_UPDATES
                                  |
             +--------------------+--------------------+
             |                    |                    |
             v                    v                    v
       Group: location       Group: websocket    Group: notifications
       Consumer(s)           Consumer(s)         Consumer(s)
             |                    |                    |
       Database work       WebSocket events     External services
Kafka delivers records to each consumer group independently. Consumers within the same group share partitions; different groups each consume the topic independently.

This avoids making one service wait for another service's processing. The services can scale and manage their own work separately.
9. Partition assignment example
Suppose RIDER_UPDATES has three partitions: 0, 1, and 2.
Case A: one consumer in a group
Group: location-service

Consumer 1 <-- Partition 0
          <-- Partition 1
          <-- Partition 2
One consumer can be assigned all partitions.
Case B: three consumers in the same group
Group: location-service

Consumer 1 <-- Partition 0
Consumer 2 <-- Partition 1
Consumer 3 <-- Partition 2
Partitions are shared among group members, so the consumers can work concurrently.
Case C: a different consumer group
Group: websocket-service

Consumer W1 <-- Partition 0
           <-- Partition 1
           <-- Partition 2
This group also receives the topic's records independently of location-service group. It does not steal or remove records from the other group.
10. Key takeaways so far
- Kafka is expensive to operate compared with simpler queue options; its capabilities should justify the added complexity.
- Topic: named stream/category of records, such as RIDER_UPDATES.
- Partition: ordered log within a topic; partitions provide distribution and parallelism.
- Key: helps determine partition routing. Using riderId can keep a rider's records on the same partition under a stable partitioning setup.
- Consumer: reads records from Kafka.
- Consumer group: consumers share partition assignments and workload within a group.
- Different consumer groups: independently consume the same topic for different downstream tasks.
- Parallelism: consumers in one group can process different partitions concurrently, but the number of partitions limits active consumer parallelism for that topic/group.
- Slow consumer: Kafka can retain events while a consumer falls behind, but the consumer's lag can grow; adding consumers only helps when partitions and workload allow more parallelism.