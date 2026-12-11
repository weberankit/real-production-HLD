# HLD: Fair Message Processing System Using Kafka

## 1. Problem Statement

Imagine we are building a messaging platform where multiple customers can send messages to their users.

A big customer gets onboarded and wants to send messages to 6–7 million users. Initially, this looks like a good thing for the business. But then smaller customers start complaining.

They are trying to send only 10–20 messages, but their messages are not going out.

### What is happening?

Initially, all customers share the same Kafka processing queue.

Suppose Customer A submits 7 million messages before Customer B submits 20 messages.

The queue looks like this:

```text
             Shared Kafka Processing Queue

Customer A:
A1 → A2 → A3 → A4 → A5 → A6 → ... → A7000000

Customer B:
                                      B1 → B2 → ... → B20
```

The messages of Customer B are sitting behind millions of messages from Customer A.

Even though:

- Servers are healthy.
- Kafka consumers are running.
- There are no errors in the logs.

Customer B still has to wait because the processing system is handling the large customer's backlog first.

### Why can't we simply add more consumers?

Because the external message provider has a strict rate limit.

```text
Maximum allowed throughput = 30 messages/second
```

We cannot:
- Create additional provider accounts.
- Use multiple API keys to bypass the limit.
- Increase the provider's sending capacity.
- Send more than 30 messages per second in total.

Adding consumers can increase our internal processing concurrency, but it cannot increase the external provider's throughput.

### Our actual challenge

We need a system that satisfies all these requirements:

1. Never exceed 30 messages per second globally.
2. Small customers must not wait behind millions of messages from a large customer.
3. Large customers must continue making progress.
4. New customers should be able to join without breaking the architecture.
5. The system should support multiple workers and remain reliable.
6. Messages should not be lost or unintentionally sent multiple times.

**Goal:** Build a fair message-processing system that distributes the available sending capacity among customers while respecting the provider's global rate limit.

---

## 2. Understand the Actual Bottleneck

Before finding a solution, understand where the bottleneck exists.

Our architecture has two different processing stages:

```text
Stage 1: Internal Processing

Kafka → Consumers → Application Processing

Stage 2: External Delivery

Application → Message Provider
```

We can scale the first stage by adding more consumers and workers.

But the second stage has a hard limit.

```text
External Provider:

Maximum = 30 messages/second
```

For example, suppose we have three workers:

```text
Worker 1 → 10 messages/sec
Worker 2 → 10 messages/sec
Worker 3 → 10 messages/sec

Total = 30 messages/sec
```

Even if we add ten more workers, the total must remain within 30 messages per second.

### How long will 7 million messages take?

```text
7,000,000 / 30 = 233,333 seconds

233,333 / 3,600 ≈ 64.8 hours
```

Therefore, even with perfect utilization, sending 7 million messages takes approximately 64.8 hours if the entire provider capacity is available to that customer.

If other customers share the capacity, the large customer's delivery will take longer.

**Important observation:** We cannot increase the provider's capacity, so we need to use its available capacity intelligently.

---

# 3. Solution 1: Priority Queue

## Idea

Our first solution can be a Priority Queue.

Instead of processing messages strictly according to arrival order, we assign priorities to customers or messages.

For example:

```text
Priority 1 → Small customers
Priority 2 → Medium customers
Priority 3 → Large customers
```

The system processes higher-priority messages first.

## How does it work?

Suppose:

```text
Customer A → 7 million messages
Customer B → 20 messages
Customer C → 10 messages
```

Initially, Customer A's messages are blocking everyone.

With a priority queue:

```text
              Priority Queue

          High Priority
          ┌───────────────┐
          │ Customer B   │
          │ Customer C   │
          └───────────────┘

          Normal Priority
          ┌───────────────┐
          │ Customer A   │
          └───────────────┘
```

The system processes messages from Customer B and Customer C first.

For example:

```text
B1 → B2 → B3 → ... → B20
C1 → C2 → ... → C10
A1 → A2 → A3 → ...
```

## Why does this solution work?

- Small customers get faster delivery.
- They don't have to wait for the large customer's entire backlog.
- We can assign different priorities to different customers.
- It is relatively simple to understand.

## What is the problem?

Consider a situation where new small customers continuously submit messages.

Because they always have higher priority, Customer A may never get an opportunity to send its messages.

This problem is called **Starvation**.

```text
Small customers continuously submit messages
                    |
                    v
             Higher priority
                    |
                    v
           Large customer waits
                    |
                    v
              Starvation
```

The large customer has millions of messages, but it cannot make sufficient progress.

### Conclusion

Priority Queue solves the immediate problem of smaller customers waiting behind a large customer.

However, priority alone does not guarantee fairness.

We need a solution where smaller customers get opportunities while larger customers also continue making progress.

---

# 4. Solution 2: Round Robin Scheduling (Interleaving Messages)

## Idea

Instead of processing all messages from one customer before moving to another, we process messages in turns.

This is called **Round Robin Scheduling**.

Every active customer gets an opportunity to process a message.

## How does it work?

Suppose we have:

```text
Customer A: A1, A2, A3, A4, A5, A6...
Customer B: B1, B2, B3
Customer C: C1, C2
```

Instead of processing all Customer A messages first:

```text
A1 → A2 → A3 → A4 → A5 → A6 → B1 → B2 → C1
```

We interleave messages:

```text
A1 → B1 → C1 → A2 → B2 → C2 → A3 → B3 → A4
```

Now every customer gets a turn.

## Architecture

```text
      Customer A Queue
              |
      Customer B Queue
              |
      Customer C Queue
              |
              v
      ┌──────────────────┐
      │ Round Robin      │
      │ Scheduler        │
      └──────────────────┘
              |
              v
       Message Workers
              |
              v
       External Provider
```

## Why does this solution work?

- A large customer's backlog cannot block all smaller customers.
- Smaller customers get opportunities to send their messages.
- Large customers also continue making progress.
- It distributes processing opportunities among active customers.
- It avoids processing one customer's entire backlog before moving to another.

## What is the problem?

Round Robin gives every customer an equal turn.

But in the real world, customers may have different service plans and requirements.

For example:

```text
Customer A → Basic Plan
Customer B → Enterprise Plan
Customer C → Premium Plan
```

Suppose all customers receive one turn:

```text
A → B → C → A → B → C
```

This does not account for different customer priorities or throughput allocations.

Another issue is that we still need to enforce the provider's global limit of 30 messages per second.

### Improvement: Weighted Round Robin

Instead of giving every customer one turn, we can assign weights.

For example:

```text
Customer A → Weight 3
Customer B → Weight 2
Customer C → Weight 1
```

The scheduler can distribute opportunities like this:

```text
A → A → A → B → B → C
```

This gives Customer A more scheduling opportunities than Customer C.

**Important:** These weights represent scheduling shares, not permission to exceed the global provider limit.

### Conclusion

Round Robin solves the starvation problem better than a simple priority queue.

Weighted Round Robin makes it possible to support different customer plans.

But we still need to solve workload isolation and global rate limiting.

---

# 5. Solution 3: Separate Promotional and Transactional Messages

## Idea

Another solution is to separate messages based on their purpose.

Not every message has the same urgency.

For example:

**Transactional messages:**
- OTP.
- Payment confirmation.
- Order confirmation.
- Delivery updates.

**Promotional messages:**
- Festival offers.
- Discounts.
- Marketing campaigns.
- Product announcements.

Transactional messages generally need faster delivery than promotional messages.

We can create separate Kafka topics for these message types.

## Architecture

```text
                 Incoming Messages
                         |
                +--------+--------+
                |                 |
                v                 v
        Transactional        Promotional
            Topic                Topic
                |                 |
                v                 v
           Consumers          Consumers
                |                 |
                v                 v
          Transactional       Promotional
             Queue              Queue
                |                 |
                +--------+--------+
                         |
                         v
                  Message Provider
```

## How does it work?

Suppose a promotional campaign contains 7 million messages.

At the same time, a customer requests an OTP.

Without separate processing paths, the OTP might be stuck behind promotional messages.

With separate topics, we can process transactional and promotional messages independently.

For example, we might initially configure:

```text
Global provider capacity = 30 messages/sec

Transactional reserved capacity = 10/sec
Promotional capacity = 20/sec
```

This is only an example policy. The actual allocation depends on business requirements.

We can also allow unused transactional capacity to be borrowed by promotional traffic, provided transactional traffic can reclaim capacity when needed.

## Why does this solution work?

- Transactional messages can receive preferential treatment.
- Promotional campaigns cannot automatically block transactional processing.
- Different message types can have different retry and scheduling policies.
- Each workload can be monitored independently.
- We can allocate capacity based on business requirements.

## What is the problem?

Separating topics does not automatically solve global rate limiting.

Consider:

```text
Transactional Worker → 20 messages/sec
Promotional Worker   → 20 messages/sec

Total = 40 messages/sec
```

But the provider only allows 30 messages per second.

Therefore, separate workers cannot independently enforce the provider's shared limit.

Another issue:

Suppose two customers are sending promotional messages.

```text
Customer A → 7 million promotional messages
Customer B → 20 promotional messages
```

Both are still in the promotional workload.

Customer B can still wait behind Customer A unless we implement customer-level fairness.

### Conclusion

Separate topics solve workload isolation between transactional and promotional messages.

But they do not solve fairness between customers within the same workload.

We still need a fair scheduler and a shared global rate limiter.

---

# 6. Final Solution: Fair Scheduler + Global Rate Limiter

This is the strongest overall approach.

Instead of allowing Kafka consumers to directly send every message to the provider, we introduce an application-level Scheduler.

The scheduler decides:

- Which customer gets the next turn?
- Which message should be selected?
- Should a transactional message receive priority?
- Should a customer receive more opportunities based on its plan?

Then a global rate limiter ensures that all workers combined never exceed 30 messages per second.

## 6.1 Understand the responsibilities

Each component has a different responsibility.

| Component | Responsibility |
|---|---|
| Kafka | Stores and distributes incoming messages |
| Kafka Consumers | Read messages and route them for further processing |
| Customer Queues | Keep customer messages logically separated |
| Scheduler | Decides which customer's message goes next |
| Global Rate Limiter | Enforces the provider's shared limit |
| Workers | Send messages to the external provider |
| Redis | Can coordinate shared scheduler and limiter state |

**Important:** Kafka does not automatically provide customer-level Round Robin scheduling. We implement this logic in our application.

## 6.2 Final Architecture

```text
                     Customers
                         |
                         v
                     Message API
                         |
              +----------+----------+
              |                     |
              v                     v
       Transactional Topic    Promotional Topic
              |                     |
              v                     v
       Kafka Consumers         Kafka Consumers
              |                     |
              +----------+----------+
                         |
                         v
              Durable Customer Queues
                         |
                         v
                 Fair Scheduler
              (Round Robin / WRR)
                         |
                         v
               Global Rate Limiter
                    (Redis)
                         |
                         v
                   Message Workers
                         |
                         v
                External Provider
                   Maximum 30/s
```

Now let's understand each step.

## 6.3 Step 1: Customers Submit Messages to Kafka

When a customer submits a campaign, our API publishes messages to Kafka.

Example:

```javascript
{
  messageId: "msg-101",
  customerId: "customer-A",
  recipientId: "user-101",
  message: "Your order has been shipped",
  messageType: "transactional"
}
```

Kafka stores these messages in topic partitions.

We can use `customerId` as a Kafka message key if we need messages belonging to the same customer to be routed consistently to a partition.

For example:

```text
Kafka Topic: MESSAGES

Partition 0:
Customer A messages

Partition 1:
Customer B messages

Partition 2:
Customer C messages
```

This is only an illustrative distribution. Kafka does not guarantee one partition per customer.

The number of partitions is selected based on throughput, ordering requirements, and parallelism.

**Important:** Kafka partitioning and customer-level scheduling are two different things.

A partition helps distribute incoming records. It does not automatically guarantee that every customer gets a fair opportunity to send messages.

## 6.4 Step 2: Kafka Consumers Move Messages into Customer Queues

Kafka consumers read messages and route them into durable customer-specific logical queues.

For example:

```text
Customer A Queue:

A1 → A2 → A3 → A4 → A5 → A6 ...

Customer B Queue:

B1 → B2 → B3

Customer C Queue:

C1 → C2
```

Now the important difference is that messages are logically separated by customer.

The scheduler can select messages from different queues independently.

### Where can we maintain these queues?

Some possible choices:

- Redis Streams.
- Database-backed queues.
- Another durable queueing system.

The selection depends on throughput, durability, ordering, and operational requirements.

For example, Redis Streams can be used to maintain customer-level message streams, while Redis sorted sets or another coordination structure can track which customers currently have pending messages.

For a large number of customers, we should shard the logical queues instead of blindly creating millions of Kafka partitions.

### Important reliability consideration

Suppose:

1. Kafka consumer reads a message.
2. It stores the message in Redis.
3. The application crashes before committing the Kafka offset.
4. Kafka delivers the same message again.

Now we might insert a duplicate.

Therefore, use a stable `messageId` and an idempotent insertion strategy.

Also, never commit the Kafka offset before the message is durably stored in the destination.

## 6.5 Step 3: Scheduler Selects the Next Customer

Now the scheduler maintains a list of customers that have pending messages.

For example:

```text
Active Customers:

Customer A → Pending messages
Customer B → Pending messages
Customer C → Pending messages
```

The scheduler uses Round Robin.

Example:

```text
Turn 1 → Customer A → A1
Turn 2 → Customer B → B1
Turn 3 → Customer C → C1

Turn 4 → Customer A → A2
Turn 5 → Customer B → B2
Turn 6 → Customer C → C2

Turn 7 → Customer A → A3
```

When a customer has no pending messages, the scheduler skips that customer.

When new messages arrive, that customer becomes active again.

### How does the scheduler know which customers are active?

We can maintain an active-customer structure.

For example:

```text
Redis:

ACTIVE_CUSTOMERS

[Customer A, Customer B, Customer C]
```

The scheduler maintains a current position.

After selecting a customer, it advances to the next active customer.

If a customer has no pending messages, it is removed from the active list until new work arrives.

This prevents the scheduler from continuously checking customers that have nothing to process.

### Simple JavaScript example

This example demonstrates the Round Robin scheduling idea.

```javascript
const queues = {
  A: ["A1", "A2", "A3", "A4"],
  B: ["B1", "B2"],
  C: ["C1", "C2"]
};

const customers = Object.keys(queues);

let currentIndex = 0;

function getNextMessage() {

  let checked = 0;

  while (checked < customers.length) {

    const customer = customers[currentIndex];

    currentIndex =
      (currentIndex + 1) % customers.length;

    checked++;

    if (queues[customer].length > 0) {

      return {
        customer,
        message: queues[customer].shift()
      };

    }
  }

  return null;
}

for (let i = 0; i < 8; i++) {
  console.log(getNextMessage());
}
```

Possible output:

```text
A → A1
B → B1
C → C1
A → A2
B → B2
C → C2
A → A3
A → A4
```

This is a simplified in-memory example.

A production scheduler needs durable queue operations, shared state, coordination between scheduler instances, and safe message acknowledgement.

## 6.6 Step 4: Apply Weighted Round Robin When Needed

Normal Round Robin gives each active customer one opportunity per cycle.

But suppose customers have different service plans.

```text
Customer A → Basic
Customer B → Premium
Customer C → Enterprise
```

We can assign weights.

Example:

```text
Customer A → Weight 1
Customer B → Weight 2
Customer C → Weight 3
```

The scheduler can allocate opportunities like this:

```text
A → B → B → C → C → C
```

This gives Customer C a larger share of scheduling opportunities.

### Why is this useful?

- Different customers can receive different service levels.
- Enterprise customers can get a larger allocation.
- Small customers still get a fair opportunity.
- Large customers continue making progress.

For more advanced fairness, we can use Deficit Round Robin, particularly when messages have different processing costs.

**Important:** Weighted scheduling determines how available capacity is shared. It does not increase the total provider capacity.

## 6.7 Step 5: Global Rate Limiter Using Redis

Now comes one of the most important parts of the architecture.

Suppose we have five workers.

```text
Worker 1 → 10 messages/sec
Worker 2 → 10 messages/sec
Worker 3 → 10 messages/sec
Worker 4 → 10 messages/sec
Worker 5 → 10 messages/sec
```

Total:

```text
10 + 10 + 10 + 10 + 10 = 50 messages/sec
```

But the provider allows only 30 messages per second.

If every worker maintains its own independent rate limiter, we can accidentally exceed the provider's limit.

### Solution: One Shared Global Rate Limiter

We can use Redis as a centralized coordination mechanism.

```text
             Worker 1
                |
             Worker 2
                |
             Worker 3
                |
             Worker 4
                |
             Worker 5
                |
                v
        +--------------------+
        |       Redis        |
        |                    |
        | Global Rate Limiter|
        |                    |
        | Maximum: 30/sec    |
        +--------------------+
                |
                v
         External Provider
```

Before sending a message, each worker requests permission from Redis.

Conceptually:

```javascript
const allowed = await acquireGlobalSlot();

if (allowed) {

  await sendMessageToProvider(message);

} else {

  // Wait and retry later.

}
```

Redis maintains shared state so that all workers coordinate with one another.

We can implement the rate limiter using Redis Lua scripts, which allow the check and update to happen atomically.

### Why atomicity matters

Suppose two workers check the remaining capacity at exactly the same time.

Without atomic coordination:

```text
Worker 1 sees 1 slot remaining
Worker 2 sees 1 slot remaining

Worker 1 sends
Worker 2 sends

Now the limit may be exceeded.
```

With an atomic Redis operation:

```text
Worker 1 → Acquires the last slot
Worker 2 → Denied
```

Only one worker can acquire that final slot.

### Which rate-limiting algorithm?

Possible algorithms include:

1. Fixed Window Counter.
2. Sliding Window Log.
3. Sliding Window Counter.
4. Token Bucket.
5. Leaky Bucket or paced scheduling.

For a strict maximum of 30 messages in every rolling second, a sliding-window log or an appropriately designed rolling-window limiter can enforce the requirement.

A simple fixed-window counter may allow bursts across window boundaries.

A paced limiter can spread requests more evenly, approximately one message every 33.3 milliseconds.

The exact implementation must match the provider's rate-limit semantics.

**Important:** If Redis is unavailable, the system should fail closed or use another proven coordination mechanism. It should not let every worker independently assume it can send 30 messages per second.

## 6.8 Step 6: Workers Send Messages

After the scheduler selects a message, the worker requests permission from the global rate limiter.

If permission is granted, it sends the message.

If permission is denied, the message remains pending and is retried later.

```text
              Scheduler
                  |
                  v
         Select Customer B
                  |
                  v
               Message B1
                  |
                  v
          Global Rate Limiter
                  |
           +------+------+
           |             |
           v             v
        Allowed        Denied
           |             |
           v             v
      Message Worker   Wait / Retry
           |
           v
    External Provider
           |
           v
        Response
       /        \
      v          v
   Success     Failure
      |          |
      v          v
  Acknowledge   Retry / DLQ
```

### What happens after success?

After the provider successfully accepts the message:

- Mark the message as accepted or sent according to the provider's response.
- Acknowledge or remove it from the pending queue.
- Update delivery status if required.

### What happens after failure?

We need a retry policy.

For example:

```text
Attempt 1 → Failed
Attempt 2 → Failed
Attempt 3 → Failed
             |
             v
       Dead Letter Queue
```

Use exponential backoff and jitter for retryable errors.

Also, an important real-world issue:

The provider might accept a message, but our worker may crash before recording the success.

In that case, we may retry a message that was already accepted.

Use provider-supported idempotency keys where available. Without them, exactly-once external delivery cannot generally be guaranteed.

---

# 7. How Does the Scheduler Work with Kafka?

This is an important distinction.

**The scheduler is not a built-in Kafka feature. It is a separate application-level service.**

Kafka handles message storage and consumption.

Our application implements the customer-level scheduling logic.

### Complete flow

```text
1. Customer submits messages
             |
             v
2. Message API publishes to Kafka
             |
             v
3. Kafka stores messages in partitions
             |
             v
4. Kafka consumers read messages
             |
             v
5. Consumers route messages to durable
   customer-specific queues
             |
             v
6. Scheduler selects the next customer
             |
             v
7. Scheduler selects a message
             |
             v
8. Worker requests a global rate-limit slot
             |
             v
9. Redis grants or denies permission
             |
             v
10. Worker sends message to provider
             |
             v
11. Update status / acknowledge / retry
```

### Why not let Kafka directly do Round Robin?

Kafka distributes records based on partitions and consumer-group assignments.

It does not automatically understand our business requirement:

```text
Customer A → 7 million messages
Customer B → 20 messages
Customer C → 10 messages
```

Kafka doesn't automatically decide that Customer B should get the next turn because Customer A has already sent many messages.

That is our application's responsibility.

We introduce the scheduler because we need business-level control over which customer's message gets processed next.

---

# 8. Handling Multiple Scheduler Instances

Now imagine the application grows.

Initially:

```text
Scheduler 1
```

Later:

```text
Scheduler 1
Scheduler 2
Scheduler 3
```

If all three schedulers independently maintain their own customer positions, they may select the same customer or make inconsistent scheduling decisions.

We need coordination.

Possible approaches:

### Option A: Partition scheduler ownership

Divide customers into fixed scheduling shards.

```text
Scheduler 1 → Shard 1 → Customers A, B, C

Scheduler 2 → Shard 2 → Customers D, E, F

Scheduler 3 → Shard 3 → Customers G, H, I
```

Each shard has one active scheduler owner.

This reduces coordination overhead.

However, the global provider rate limiter must still be shared across all schedulers and workers.

### Option B: Shared scheduler state

Maintain customer scheduling information in Redis or another coordination store.

For example:

```text
Customer A → Current position
Customer B → Current position
Customer C → Current position

Active customer list
Customer weights
Pending message counts
```

Use atomic operations or ownership mechanisms to prevent multiple schedulers from incorrectly advancing the same scheduling state.

### Important consideration

Do not simply run multiple independent Round Robin loops and assume they will remain fair.

The scheduler needs a clear ownership and coordination strategy.

---

# 9. How Does the System Scale When More Customers Join?

Suppose initially we have 100 customers.

Later, we have 10,000 customers.

We should not create one Kafka partition for every customer.

Instead:

1. Kafka partitions distribute incoming messages.
2. Consumers route messages into logical customer queues.
3. Queue storage is distributed across a fixed number of shards.
4. The scheduler tracks customers with pending messages.
5. Scheduler instances own different shards.
6. Workers scale horizontally.
7. All workers use the same global provider rate limiter.

Example:

```text
                  Kafka
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Shard 1   Shard 2   Shard 3
          |         |         |
          v         v         v
      Scheduler Scheduler Scheduler
          |         |         |
          +---------+---------+
                    |
                    v
           Global Rate Limiter
                    |
                    v
               Worker Pool
                    |
                    v
             External Provider
                  30/sec
```

The number of workers can increase, but the total provider throughput remains 30 messages per second.

**Remember:** Horizontal scaling improves internal processing capacity, not the external provider's hard sending limit.

---

# 10. Final Optimized Architecture

Now combine the useful ideas from all four solutions.

| Component | Why we use it |
|---|---|
| Kafka | Durable incoming event stream |
| Separate topics | Isolate transactional and promotional workloads |
| Customer queues | Keep customer messages logically separated |
| Fair scheduler | Prevent customer starvation |
| Weighted Round Robin | Support different customer service plans |
| Redis global limiter | Enforce 30 messages/sec across all workers |
| Worker pool | Perform external message delivery |
| Retry and DLQ | Handle failures |
| Idempotency | Protect against duplicate processing effects |

### Final architecture

```text
                       CUSTOMERS
                           |
                           v
                       MESSAGE API
                           |
                +----------+----------+
                |                     |
                v                     v
         TRANSACTIONAL            PROMOTIONAL
             TOPIC                   TOPIC
                |                     |
                v                     v
         KAFKA CONSUMERS        KAFKA CONSUMERS
                |                     |
                +----------+----------+
                           |
                           v
                DURABLE CUSTOMER QUEUES
                           |
                           v
                   FAIR SCHEDULER
                (Round Robin / WRR)
                           |
                           v
                GLOBAL RATE LIMITER
                      (Redis)
                           |
                           v
                     WORKER POOL
                           |
                           v
                  EXTERNAL PROVIDER
                       30/sec
                           |
                  +--------+--------+
                  |                 |
                  v                 v
                SUCCESS           FAILURE
                  |                 |
                  v                 v
               ACK / UPDATE    RETRY / DLQ
```

### Why is this architecture better?

1. Small customers do not have to wait for the large customer's entire backlog.
2. Large customers continue making progress.
3. Different customer plans can receive different scheduling shares.
4. Transactional and promotional messages can have different policies.
5. All workers share one global rate limiter.
6. Workers can scale horizontally.
7. Durable queues and idempotency help protect against message loss and duplicate effects.
8. The system can support more customers through queue sharding and distributed scheduler ownership.

---

# 11. Important Trade-offs

| Solution | What it solves | What it doesn't solve |
|---|---|---|
| Priority Queue | Gives important customers preference | Can cause starvation |
| Round Robin | Provides fair turns | Doesn't account for different service plans |
| Separate Topics | Isolates message types | Doesn't guarantee customer-level fairness |
| Fair Scheduler | Controls which customer gets the next turn | Needs coordination and durable queue management |
| Global Rate Limiter | Enforces shared provider throughput | Doesn't decide which customer deserves capacity |

### Fairness vs Priority vs Rate Limiting

These are three different concepts.

**Fairness:** Every active customer gets a reasonable opportunity to send messages.

**Priority:** Important messages can be processed before less urgent messages.

**Rate Limiting:** The total sending rate never exceeds the provider's allowed capacity.

Our final architecture needs all three.

---

# 12. Additional Production Considerations

These are important when moving from a basic HLD to a production-ready design.

## 12.1 Backpressure

Suppose customers submit 100,000 messages per second, but the provider can send only 30 per second.

Our incoming traffic is much higher than our outgoing capacity.

The backlog will continuously grow.

We need:
- Queue-depth monitoring.
- Storage capacity planning.
- Customer quotas.
- Campaign acceptance limits.
- Backpressure when storage or downstream capacity is exhausted.

A scheduler cannot fix an incoming rate that permanently exceeds the system's sustainable storage and processing capacity.

## 12.2 Retry and Dead Letter Queue

Some messages may fail because of:

- Temporary provider errors.
- Network timeouts.
- Invalid recipients.
- Provider outages.

We should classify failures.

```text
Retryable error:
  Temporary network failure
  Provider 5xx
  Temporary rate-limit response

Non-retryable error:
  Invalid recipient
  Invalid message format
```

Use bounded retries with exponential backoff and jitter.

After repeated failures, move messages to a DLQ.

## 12.3 Monitoring

We should monitor:

| Metric | Why it matters |
|---|---|
| Queue depth per customer | Identify customers with growing backlogs |
| Oldest message age | Detect delayed messages |
| Messages sent per second | Verify provider throughput |
| Provider rate-limit errors | Detect limit violations |
| Customer delivery latency | Measure fairness and SLA performance |
| Retry count | Detect delivery problems |
| Scheduler utilization | Detect scheduling bottlenecks |
| Redis latency | Detect coordination bottlenecks |

## 12.4 Fairness Does Not Mean Every Customer Gets the Same Delivery Time

A customer with 7 million messages cannot receive the same completion time as a customer with 20 messages.

Fairness means customers receive reasonable access to available capacity.

It does not mean every campaign completes simultaneously.

We should define explicit service-level objectives, such as:

- Maximum waiting time for small transactional messages.
- Minimum throughput share for large campaigns.
- Maximum allowed queue age.
- Priority rules for urgent messages.

---

# 13. Final Interview Explanation

If an interviewer asks how you would solve this problem, explain it progressively.

**First: Identify the problem.**

One large customer is sending millions of messages, and smaller customers are stuck behind its backlog. The provider has a hard global limit of 30 messages per second.

**Second: Try a Priority Queue.**

We can prioritize smaller customers, but this can starve large customers.

**Third: Try Round Robin.**

We can interleave messages between customers so everyone gets a turn. However, equal turns do not account for different customer plans.

**Fourth: Separate message types.**

We can create separate transactional and promotional topics because they have different urgency requirements. But this does not solve customer-level fairness.

**Finally: Introduce a Fair Scheduler and Global Rate Limiter.**

I would maintain durable customer-specific logical queues. A scheduler would select messages using Round Robin or Weighted Round Robin. Before sending, workers would acquire permission from a shared Redis-based global rate limiter.

This ensures:
- Small customers get processing opportunities.
- Large customers continue making progress.
- Transactional messages can receive appropriate priority.
- The combined sending rate never intentionally exceeds 30 messages per second.

---

# 14. Imp points

1. Kafka stores and distributes messages; it does not automatically implement customer-level fair scheduling.
2. Priority Queue can cause starvation.
3. Round Robin provides fair turns among active customers.
4. Weighted Round Robin supports different customer plans.
5. Separate Kafka topics isolate transactional and promotional workloads.
6. Customer-specific queues allow the scheduler to select messages independently.
7. The scheduler decides which customer's message should go next.
8. Redis can coordinate a shared global rate limiter.
9. Multiple workers must share the same rate-limit state.
10. More workers cannot increase the external provider's 30 messages/sec limit.
11. Durable queues, retries, idempotency, and DLQs are essential for reliability.
12. Distributed schedulers need ownership and coordination.

## The Complete Flow to Remember

```text
Customers
    |
    v
Message API
    |
    v
Kafka
    |
    v
Kafka Consumers
    |
    v
Customer-Specific Queues
    |
    v
Fair Scheduler
    |
    v
Global Rate Limiter (Redis)
    |
    v
Message Workers
    |
    v
External Provider (30/sec)
```

**Core system-design lesson:**

When multiple customers share a resource with a fixed throughput limit, simply adding more consumers does not solve the problem.

We need to control how the available capacity is distributed.

That is why we introduce fair scheduling and global rate limiting.