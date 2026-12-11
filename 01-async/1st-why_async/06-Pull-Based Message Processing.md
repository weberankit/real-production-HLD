Pull-Based Message Processing
1. Why Do We Need Pull-Based Processing?
In Previous Solution , RabbitMQ delivers messages to consumers using a push-based approach. The broker sends messages to workers as they become available, while managing acknowledgments and delivery.

Another approach is pull-based message processing.

In a pull-based system, workers actively request messages from the message broker when they are ready to process them. The worker controls how many messages it fetches and when it fetches them.

This can be useful when workers need more control over their processing rate, or when we want consumers to fetch work in batches.
2. Architecture Diagram
```mermaid
flowchart TD
    C[Client] --> LB[Load Balancer]
    LB --> A1[Application Server 1]
    LB --> A2[Application Server 2]
    LB --> A3[Application Server 3]

    A1 -->|Publish task| Q
    A2 -->|Publish task| Q
    A3 -->|Publish task| Q

    Q[(Message Queue)]

    W1[Worker 1] -->|Poll / Fetch messages| Q
    W2[Worker 2] -->|Poll / Fetch messages| Q
    W3[Worker 3] -->|Poll / Fetch messages| Q

    W1 --> EP[External Service]
    W2 --> EP
    W3 --> EP
```
In this architecture, the application servers publish tasks to the queue, but workers are responsible for requesting messages from it.
3. How It Works
1. A client makes a request that requires background processing, such as sending an email.
2. The load balancer routes the request to an application server.
3. The application server publishes a task to the message queue.
4. The queue stores the task until a worker fetches it.
5. A worker polls the queue and requests available messages.
6. The queue returns messages to the worker.
7. The worker processes the task.
8. If processing succeeds, the worker deletes or acknowledges the message so it is not delivered again.
9. If processing fails, the message remains eligible for retry according to the queue's retry and visibility settings.
10. If a message repeatedly fails, it can eventually be moved to a Dead Letter Queue (DLQ) for investigation.
4. Example: AWS SQS Worker
With Amazon SQS, a worker can receive messages, process them, and delete them after successful processing.
Pseudocode
while true:
    messages = receive_messages_from_sqs()

    for message in messages:
        try:
            perform_task(message)

            if task_succeeded:
                delete_message_from_sqs(message)

        except error:
            # Do not delete the message.
            # It can become available for retry after
            # the visibility timeout expires.
            handle_failure(error)
What happens when processing fails?
- When a worker receives a message, SQS temporarily hides it from other consumers using a visibility timeout.
- If the worker successfully processes the message, it deletes it from the queue.
- If the worker fails before deleting it, the message becomes visible again after the visibility timeout.
- After the configured number of receives, the message can be moved to a Dead Letter Queue (DLQ), if one is configured.
Important: Message retention TTL and visibility timeout are different. Retention controls how long a message can remain in the queue. Visibility timeout controls how long a received message stays hidden from other workers while it is being processed.


## Scenario: Rider Real-Time Location Updates

Suppose a delivery rider is moving, and his location is continuously updated. We send these location updates to an SQS queue, where workers pull and process them.

```text
Location Update 1 → 10:00:01 → (18.520, 73.856)
Location Update 2 → 10:00:02 → (18.522, 73.858)
Location Update 3 → 10:00:03 → (18.524, 73.860)
```

However, with a normal SQS Standard queue, message delivery order is not guaranteed. A worker might process a newer location update before an older one, causing the customer's map to display an outdated rider location if the older update overwrites the newer one.

### Solution: SQS FIFO with `MessageGroupId`

To maintain the order of location updates for a particular rider, we use an SQS FIFO queue and assign the same `MessageGroupId` to all messages belonging to that rider.

```json
{
  "MessageBody": "Rider location: 18.520, 73.856",
  "MessageGroupId": "RIDER-101"
}
```

All subsequent location updates from that rider use the same group ID.

```text
SQS FIFO
│
├── RIDER-101
│     ├── Location Update 1
│     ├── Location Update 2
│     └── Location Update 3
│
├── RIDER-102
│     ├── Location Update 1
│     └── Location Update 2
```

SQS FIFO preserves the processing order of messages within the same group, so `RIDER-101`'s location updates are processed sequentially, while updates belonging to different riders can be processed concurrently.

### Conclusion

By using `MessageGroupId`, we maintain the order of location updates for the same rider, preventing older updates from being processed ahead of newer ones and helping avoid incorrect location updates.