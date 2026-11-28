 In previous Rider example
 Problem: Slow Message Processing and Repeated Logic Across Workers
Whenever a rider's location changes, we need to perform multiple operations, such as updating and storing the location in the database, emitting WebSocket events, running the email model, and triggering third-party notification services. Since all these operations are time-consuming, especially when external services are involved, every worker has to execute multiple tasks for each message, increasing processing time and reducing throughput. Additionally, we have to write and maintain the same logic across multiple workers, making the system more complex and harder to manage. As the incoming message rate increases, workers take longer to process messages, causing the queue backlog to grow.

imp- this thing we can also solve by aws sqs but that will be very tough lots of custom things need to be done . so moving to kafka which provide many inbuilt and top on stuff .

Solution: Introduce Kafka as an event streaming platform to decouple these operations, allowing independent consumers to process each event in parallel without blocking one another. will discuss in next