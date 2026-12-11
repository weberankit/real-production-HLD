Database-Backed Task Manager with Registered Workers
1. Why Do We Need This Solution?
In Solution previous, the centralized task server stores pending email tasks in its own memory and distributes them to workers.

This gives all application servers one place to submit tasks, but it still leaves us with important problems:
- If the task server restarts, tasks stored only in its memory can be lost.
- If a worker receives a task and crashes, we need a way to recover that task.
- If we delete a task as soon as it is assigned, a worker failure can cause permanent message loss.
- We need to know which workers are available before assigning them tasks.
- If workers repeatedly ask the Task Manager whether a task is available, those polling requests can create unnecessary overhead, especially when there is no work.
In this solution, we introduce MongoDB as persistent storage, a Task Manager, and a group of registered workers.

Workers register with the Task Manager and periodically send heartbeats. Instead of deleting a task when it is assigned, the Task Manager records which worker owns it and when that assignment expires. The Task Manager can then retry or reassign the task if the worker stops responding.

The Task Manager also pushes tasks to available workers. This is a push-based dispatch approach, rather than making every worker continuously poll for new tasks.
2. Architecture Diagram
```mermaid
flowchart TD
    C[Client] --> LB[Load Balancer]

    LB --> A1[Application Server 1]
    LB --> A2[Application Server 2]
    LB --> A3[Application Server 3]

    A1 -->|Submit email task| TM[Task Manager]
    A2 -->|Submit email task| TM
    A3 -->|Submit email task| TM

    TM <-->|Read and update task records| DB[(MongoDB\nTasks + Workers)]

    W1[Email Worker 1] -->|Register + heartbeat| TM
    W2[Email Worker 2] -->|Register + heartbeat| TM
    W3[Email Worker 3] -->|Register + heartbeat| TM

    TM -->|Push task to selected worker| W1
    TM -->|Push task to selected worker| W2
    TM -->|Push task to selected worker| W3

    W1 --> EP[Email Provider]
    W2 --> EP
    W3 --> EP

    W1 -->|Acknowledge result| TM
    W2 -->|Acknowledge result| TM
    W3 -->|Acknowledge result| TM
```
What Does Each Component Do?
- Application Servers: Accept client requests and submit email tasks to the Task Manager.
- Task Manager: Stores task information, maintains worker status, selects an available worker, assigns tasks, and handles acknowledgments and retries. It is stateless with respect to task data: MongoDB holds the durable state, not the manager process's local memory.
- MongoDB: Stores tasks and worker information so that this state does not depend on the Task Manager's local memory.
- Workers: Register with the Task Manager, receive assigned tasks, send emails, and acknowledge the result.
- Email Provider: Delivers the actual email.
Important: The Task Manager does not store the only copy of a task in its own memory. MongoDB is the persistent source of task and worker state. If the manager restarts, it can reload that state; however, a single manager instance being down can still interrupt dispatch until it recovers or another manager instance is available.

3. How It Works
Step 1: The application server submits a task
1. A client performs an action that requires an email, such as signing up.
2. The load balancer routes the request to an application server.
3. The application server submits the email task to the Task Manager.
4. The Task Manager stores the task in MongoDB with a status such as pending.
5. The application server can return a response without waiting for the email to be sent.
Step 2: Workers register with the Task Manager
1. When a worker starts, it calls a registration API on the Task Manager.
2. The Task Manager records the worker's ID and its status in MongoDB.
3. The worker is now known to the Task Manager and can be considered for task assignment.
For example, the registration record can contain:
- worker_id: identifies the worker.
- status: indicates whether the worker is available or unavailable.
- last_heartbeat_at: records when the worker last reported that it was alive.
Step 3: Workers send heartbeats
A worker may register successfully and then crash a few minutes later. Registration alone does not prove that the worker is still running.

To detect this:
1. Each worker periodically sends a heartbeat to the Task Manager.
2. The Task Manager updates that worker's last_heartbeat_at value in MongoDB.
3. The Task Manager checks the last heartbeat time of registered workers.
4. If a worker has not sent a heartbeat within the configured timeout, the Task Manager marks it as unhealthy or dead.
Example from these notes: A worker sends a heartbeat every 10 seconds. If no heartbeat is received for 20 seconds, the Task Manager can mark that worker as dead.

These are example intervals, not fixed rules. The values should be tuned to the application's network conditions and workload.

This periodic health signal is called a heartbeat.
Step 4: The Task Manager assigns a task to a worker
1. The Task Manager looks for a pending task in MongoDB.
2. It checks the registered workers and selects an available worker. The simple approach in these notes is to choose a worker from the available workers, for example, at random.
3. Before sending the task, the Task Manager updates the task record in MongoDB.
4. It records the assigned worker's ID and an assignment timeout (or lease expiration time).
5. The Task Manager pushes the task to the selected worker.
6. The worker starts processing the task.
The important change: The Task Manager does not delete the task from MongoDB just because it has sent the task to a worker. It records that the task is currently assigned and keeps the task available for recovery if the worker fails.
Step 5: The worker processes the task and acknowledges it
1. The worker receives the task from the Task Manager.
2. It sends the email through the email provider.
3. After successful processing, the worker sends an acknowledgment (ACK) to the Task Manager.
4. The Task Manager updates the task in MongoDB to completed.
The task should only be considered successfully completed after the Task Manager receives the required acknowledgment. A completed task can be retained for a defined period and cleaned up later; it should not be deleted merely because it was assigned.
Step 6: Recover a task if a worker goes down
Suppose Worker 1 receives a task, but crashes before sending an acknowledgment.
1. The task remains in MongoDB with Worker 1 recorded as its assigned worker.
2. The task also has an assignment time or lease-expiration time.
3. The Task Manager does not receive an acknowledgment before the timeout expires.
4. The Task Manager treats the assignment as failed or expired.
5. It makes the task eligible for another attempt, increments the retry count, and assigns it to another healthy worker.
6. The new worker processes the task and sends an acknowledgment when it succeeds.
The same recovery process can be used when the heartbeat monitor detects that the assigned worker is dead.
Step 7: Handle messages that keep failing
Retries help when a failure is temporary. However, some messages may be invalid or corrupted. Such a message can fail every time it is retried.

To avoid retrying forever:
1. Maintain a retry count for each task.
2. Increment the count when an attempt fails or its assignment times out.
3. Set a maximum retry limit.
4. Once the limit is reached, stop automatically retrying the task and mark it as failed for investigation.
Task Lifecycle Sketch
```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Assigned: Choose healthy worker
    Assigned --> Processing: Worker receives task
    Processing --> Completed: Success + ACK received
    Assigned --> RetryPending: Worker dies or ACK timeout
    Processing --> RetryPending: Attempt fails
    RetryPending --> Assigned: Retry count below limit
    RetryPending --> Failed: Retry limit reached
    Completed --> [*]
    Failed --> [*]
```
Worker Registration and Heartbeat Sketch
```mermaid
sequenceDiagram
    participant W as Worker
    participant TM as Task Manager
    participant DB as MongoDB

    W->>TM: Register worker (worker_id)
    TM->>DB: Save worker status and last_heartbeat_at
    DB-->>TM: Saved
    TM-->>W: Registration successful

    loop Every 10 seconds (example)
        W->>TM: Heartbeat
        TM->>DB: Update last_heartbeat_at
        DB-->>TM: Updated
    end

    Note over TM,DB: If no heartbeat is received within the example 20-second timeout, mark the worker unhealthy.
```
Task Assignment and Recovery Sketch
```mermaid
sequenceDiagram
    participant A as Application Server
    participant TM as Task Manager
    participant DB as MongoDB
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant EP as Email Provider

    A->>TM: Submit email task
    TM->>DB: Store task as pending
    DB-->>TM: Task saved

    TM->>DB: Select task and record worker_id + lease timeout
    DB-->>TM: Assignment recorded
    TM->>W1: Push task
    W1->>EP: Send email

    alt Worker succeeds and ACK reaches Task Manager
        W1->>TM: ACK success
        TM->>DB: Mark task completed
    else Worker stops or ACK is not received before timeout
        TM->>DB: Increase retry count and make task eligible again
        TM->>DB: Assign task to another worker
        TM->>W2: Push task
        W2->>EP: Retry email delivery
        W2->>TM: ACK success
        TM->>DB: Mark task completed
    end
```
4. Advantages
- Persistent task storage: MongoDB stores tasks, so pending work is not lost just because the Task Manager process restarts.
- Task recovery: A task can be reassigned if its worker crashes or does not acknowledge it before the timeout.
- Worker health monitoring: Heartbeats help the Task Manager detect workers that have stopped responding.
- No deletion on assignment: The task remains in the database until its processing result is known, making recovery possible.
- Controlled assignment: The Task Manager records the worker ID and assignment timeout for each in-progress task.
- Reduced polling for task availability: Workers register and receive pushed tasks instead of continuously asking whether work is available.
- Retry tracking: A retry count and maximum retry limit help control repeated failures.
- Independent worker scaling: More workers can be registered to increase processing capacity.
5. Limitations
Problem 1: The Task Manager can still become a bottleneck
The Task Manager handles task submission, worker registration, heartbeats, worker selection, dispatch, acknowledgments, and retries.

As the number of workers and tasks grows, this service may receive too many requests and become a bottleneck. Running multiple Task Manager instances can help, but task assignment must be coordinated safely through MongoDB.
Problem 2: MongoDB can become a bottleneck
The Task Manager frequently reads and updates task records, worker records, heartbeat timestamps, assignment timeouts, and retry counts.

A large number of workers and tasks can create heavy database traffic. Task assignment also needs atomic updates so two Task Manager instances do not assign the same pending task at the same time.
Problem 3: A worker can send an email but fail before the ACK is recorded
A worker may successfully send an email and then crash before its acknowledgment reaches the Task Manager.

The Task Manager may eventually reassign the task, causing another worker to send the same email again. Therefore, this design provides retry-based recovery but does not guarantee exactly-once email delivery.
Problem 4: Heartbeat detection takes time
The Task Manager cannot know immediately that a worker has crashed. It must wait until the heartbeat timeout expires.

A timeout that is too short can mark a slow but healthy worker as dead. A timeout that is too long delays recovery.
Problem 5: A lock or assignment timeout can expire while a worker is still working
If a task takes longer than its assignment timeout, the Task Manager may assign it to another worker even though the original worker is still processing it.

The system needs a suitable timeout and, for long-running tasks, a way for the worker to renew its assignment lease.
Problem 6: Invalid messages can consume worker capacity
A corrupted or invalid message may fail on every attempt. Without a maximum retry limit, the system can waste resources repeatedly processing it.
Problem 7: Push delivery adds worker-connection complexity
Because the Task Manager pushes tasks to workers, it needs a reliable way to reach each registered worker, such as a reachable worker endpoint or a maintained connection.

The system must also avoid sending more tasks to a worker than it can handle.
6. Conclusion
This solution improves upon Solution B by moving task and worker state into MongoDB and introducing worker registration, heartbeats, push-based task assignment, acknowledgments, assignment timeouts, and retries.

The Task Manager can now identify unhealthy workers and reassign tasks that were not acknowledged. Keeping tasks in the database until their outcome is known makes recovery possible even when a worker crashes.

However, the Task Manager still performs many responsibilities, and MongoDB receives frequent reads and writes. We must also handle duplicate email delivery, heartbeat timeouts, and repeated failures carefully.

This design improves upon last Solution  by replacing in-memory task storage with MongoDB and introducing worker registration, heartbeat monitoring, task assignment, locking, and retry handling.

We have also implemented a push-based task-dispatch mechanism, where the Task Manager selects available workers and directly sends tasks to them.

However, the Task Manager is responsible for many things: worker management, task distribution, acknowledgments, retries, and failure recovery. MongoDB also receives frequent reads and writes.

As the system grows, maintaining all this custom task-dispatching logic can become complicated.

Our next solution will explore a dedicated message broker such as RabbitMQ. Instead of implementing task delivery and acknowledgment management ourselves, we can delegate these responsibilities to the broker.