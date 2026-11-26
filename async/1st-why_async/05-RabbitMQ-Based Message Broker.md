RabbitMQ-Based Message Broker
1. Why Do We Need This Solution?
In Solution C, we built our own push-based task dispatcher.

The Task Manager was responsible for:
- Storing pending tasks in MongoDB.
- Keeping track of registered workers and their heartbeats.
- Selecting an available worker and assigning a task.
- Managing task locks and timeouts.
- Receiving acknowledgments from workers.
- Retrying tasks when workers fail.
This approach works, but we are building and maintaining many messaging features ourselves. As the system grows, the Task Manager becomes more complex, and MongoDB receives frequent reads and writes for task assignment and status updates.

Instead of managing message delivery ourselves, we can introduce a dedicated message broker such as RabbitMQ.

RabbitMQ will hold messages in queues and deliver them to connected workers. It also provides consumer acknowledgments and can requeue messages that were delivered but not acknowledged when a consumer connection or channel closes.

The important point is that this is still a push-based design. The difference is that RabbitMQ, rather than our custom Task Manager, is responsible for delivering queued messages to consumers.
2. Architecture Diagram
```mermaid
flowchart TD
    C[Client] --> LB[Load Balancer]

    LB --> A1[Application Server 1]
    LB --> A2[Application Server 2]
    LB --> A3[Application Server 3]

    subgraph RMQ[RabbitMQ]
        EX[Email Exchange]
        Q[(Durable Email Queue)]
        EX -->|Routing key: email.send| Q
    end

    A1 -->|Publish email message| EX
    A2 -->|Publish email message| EX
    A3 -->|Publish email message| EX

    Q -->|Push message| W1[Email Worker 1]
    Q -->|Push message| W2[Email Worker 2]
    Q -->|Push message| W3[Email Worker 3]

    W1 -->|Send email| EP[Email Provider]
    W2 -->|Send email| EP
    W3 -->|Send email| EP

    W1 -->|ACK / NACK| RMQ
    W2 -->|ACK / NACK| RMQ
    W3 -->|ACK / NACK| RMQ

    RMQ -.->|Publisher confirm| A1
    RMQ -.->|Publisher confirm| A2
    RMQ -.->|Publisher confirm| A3
```
What each component does:
- Application servers: Create email tasks and publish messages to RabbitMQ.
- Exchange: Receives published messages and routes them to the appropriate queue using routing rules.
- Email queue: Holds messages until they can be delivered to a worker.
- Email workers: Subscribe to the queue and process messages delivered by RabbitMQ.
- Email provider: Sends the actual email to the recipient.
- ACK / NACK: Workers acknowledge successful processing or negatively acknowledge a message that could not be processed.
- Publisher confirm: RabbitMQ confirms to the publishing application that it has accepted responsibility for a published message. This is different from a worker's ACK.
Database note: In this design, RabbitMQ is responsible for holding and distributing pending email messages. MongoDB is no longer needed as the task-dispatch queue. We can still use a database for application data, task history, or reporting, but it is separate from RabbitMQ's message-delivery responsibility.

3. How It Works
1. A client requests an action that requires an email, such as signing up.
2. The load balancer routes the request to an application server.
3. The application server creates an email message containing the required information, such as a task ID, recipient, template, and relevant data.
4. The application server publishes the message to RabbitMQ's email exchange.
5. The exchange routes the message to the email queue using its routing key and queue binding.
6. RabbitMQ stores the message in the queue. For reliable delivery across broker restarts, the queue should be durable and the published message should be persistent. The publisher should also use publisher confirms.
7. The application server can return a response to the client after the message has been safely accepted according to the publishing-confirmation strategy.
8. Email workers connect to RabbitMQ and subscribe as consumers of the email queue.
9. RabbitMQ pushes messages from the queue to available consumers, subject to their configured prefetch limits.
10. The worker sends the email through the external email provider.
11. After successful processing, the worker sends an acknowledgment (ACK) to RabbitMQ.
12. RabbitMQ can then remove that acknowledged message from the queue.
Message Delivery Flow
```mermaid
sequenceDiagram
    participant A as Application Server
    participant R as RabbitMQ
    participant W as Email Worker
    participant E as Email Provider

    A->>R: Publish email message
    R-->>A: Publisher confirm
    R->>W: Push message
    W->>E: Send email
    E-->>W: Send result
    W->>R: ACK after successful processing
    Note over R: Acknowledged message can be removed from the queue
```
Handling Worker Failure
Suppose a worker receives a message but crashes before acknowledging it.
1. RabbitMQ detects that the worker's channel or connection has closed.
2. The message remains unacknowledged.
3. RabbitMQ requeues the unacknowledged message.
4. Another connected worker can receive the message and try processing it.
This means we no longer need our own Task Manager to find every task assigned to a failed worker and manually make those tasks available again. RabbitMQ handles the requeueing of unacknowledged deliveries when the consumer connection or channel closes.

Failure detection is not instantaneous; RabbitMQ first needs to detect that the connection or channel is gone.
Handling Failed Messages and Retries
Not every failure should be retried in exactly the same way.
- Temporary failure: The worker may negatively acknowledge (NACK) the message and request requeueing, or route it through a configured retry mechanism.
- Repeated failure: A retry limit and delay should prevent a message from being retried continuously without a break.
- Permanent failure: The message can be rejected without requeueing and routed to a Dead Letter Exchange (DLX), if one is configured. Messages in the resulting dead-letter queue can be inspected later.
A common retry design uses a retry queue with a message TTL and dead-letter routing back to the original queue. RabbitMQ also supports delayed-retry features for quorum queues.
Controlling How Many Messages a Worker Receives
RabbitMQ supports a setting called prefetch.

Prefetch limits how many messages can be delivered to a consumer without acknowledgment.

For example, if a worker has a prefetch count of 1, RabbitMQ will not send it another message until it acknowledges the current one. This can help prevent a slow worker from receiving more tasks than it can handle.

The right prefetch value depends on the workload and worker capacity.
4. Advantages
- Less custom dispatching logic: We no longer need to build our own worker-selection and message-delivery mechanism inside the Task Manager.
- Push-based delivery: Workers subscribe to a queue, and RabbitMQ pushes messages to them when they can receive more work.
- Acknowledgment support: Workers acknowledge messages after successful processing. Unacknowledged messages can be requeued when a consumer connection or channel closes.
- Task buffering: Messages can wait in the queue when workers are busy or temporarily unavailable.
- Independent scaling: We can add more worker instances to increase processing capacity without changing the application servers.
- Controlled message delivery: Prefetch limits help control the number of unacknowledged messages delivered to each worker.
- Routing flexibility: Exchanges and routing keys allow messages to be directed to different queues as the system grows.
- Durable messaging options: Durable queues, persistent messages, and publisher confirms can improve protection against message loss during broker restarts and publishing failures.
5. Limitations
Problem 1: RabbitMQ becomes a critical dependency
Application servers depend on RabbitMQ to publish messages, and workers depend on it to receive messages.

If RabbitMQ is unavailable, new messages may not be accepted and workers may not receive tasks. A production deployment needs an appropriate availability and recovery strategy for the broker.
Problem 2: Duplicate processing is still possible
A worker might successfully send an email but crash before sending its ACK.

RabbitMQ may then requeue the unacknowledged message and deliver it to another worker. The email could be sent twice.

Therefore, workers should be designed to handle duplicate deliveries safely. A stable task ID and application-level idempotency checks can help. RabbitMQ acknowledgments do not provide exactly-once email delivery.
Problem 3: Retries need careful configuration
If a worker immediately requeues a message that always fails, the message may repeatedly return to the queue and consume resources.

We need retry limits, appropriate delays, and a dead-letter strategy for messages that cannot be processed successfully.
Problem 4: Messages can build up in the queue
If application servers publish messages faster than workers can process them, the queue can grow continuously.

We need monitoring, capacity planning, and enough worker capacity to keep up with incoming tasks.
Problem 5: The broker needs operational management
RabbitMQ introduces another infrastructure component that must be deployed, monitored, secured, upgraded, and backed up or recovered as appropriate.

Using a message broker reduces custom application logic, but it does not remove the need to manage infrastructure.
Problem 6: Publishing also needs reliability handling
A network failure can happen while an application server is publishing a message. The application server may not know whether RabbitMQ accepted it.

Publisher confirms help the application determine whether the broker accepted responsibility for the message. The publishing application must also handle missing confirmations and retries carefully to avoid losing messages or creating duplicates.
6. Conclusion
This design replaces our custom push-based task dispatcher with RabbitMQ, a dedicated message broker.

Application servers publish email messages to an exchange, RabbitMQ routes them to a queue, and connected workers receive messages through push-based delivery. Workers acknowledge successful processing, while unacknowledged messages can be requeued when a consumer connection or channel closes.

We no longer need to implement all task-delivery and acknowledgment coordination inside our own Task Manager. RabbitMQ provides these messaging capabilities, along with routing, prefetch controls, and options for durable messaging and retries.

However, duplicate processing is still possible, retry policies must be configured carefully, and RabbitMQ itself becomes a critical infrastructure dependency.

The next step should focus on improving broker availability, preventing duplicate side effects through idempotency, and designing reliable retry and dead-letter handling.
7. Key Difference from Solution C
Area	Solution C: Custom Push Dispatcher	Solution D: RabbitMQ
Task storage	MongoDB	RabbitMQ queue
Task delivery	Task Manager selects and pushes tasks	Broker pushes messages to consumers
Worker tracking	Custom registration and heartbeat logic	Consumers maintain connections to RabbitMQ
Acknowledgment	Worker ACKs Task Manager	Worker ACKs RabbitMQ
Failure recovery	Task Manager checks assignments and retries	Broker requeues unacknowledged deliveries after connection/channel closure
Message routing	Custom application logic	Exchanges, bindings, and routing keys
Flow control	Custom worker/task logic	Consumer prefetch


The key difference is who manages message distribution and delivery. Both designs are push-based, but Solution C implements the dispatcher ourselves, while Solution D delegates message delivery to RabbitMQ.