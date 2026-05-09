## Advantages & Disadvantages

### Advantages of Microservices

- **Independent Deployment :** Each service can be developed, tested, and deployed independently without affecting other services. This helps teams release features faster.
- **Better Scalability :** Only the services with high traffic need to be scaled. Example:
	- Notification Service may require many instances
	- Admin Service may require very few instances
- **Technology Flexibility :** Different services can use different technologies based on requirements. Example:
	- One service can use Java
	- Another can use Python or Node.js
	- Services can even use different databases
- **Fault Isolation :** If one service fails, the entire application may still continue working. Example, If Notification Service goes down, Order Service may still process orders.
- **Smaller and Easier Codebase :** Each service focuses on a single business responsibility, making code easier to understand and maintain.
- **Team Independence :** Different teams can work on different services independently without too much dependency on other teams.
### Disadvantages of Microservices

- **Increased Complexity :** Managing many services is much more complex than managing a single application. You need:
	- Service communication
	- API gateways
	- Load balancing
	- Service discovery
	- Monitoring
	- Distributed logging
- **Data Consistency Challenges :** Since every service has its own database, maintaining consistency between services becomes difficult. Usually handled using:
	- Events
	- Message brokers
	- Saga Pattern
	- Eventual consistency
- **Network Communication Overhead :** Services communicate over network calls (REST, Kafka, gRPC, etc.), which are slower and less reliable than method calls inside a monolithic application.
- **Difficult Debugging :** Tracing a request across multiple services can be difficult because one request may travel through many services.
- **Deployment and DevOps Effort :** Microservices require strong DevOps support:
	- Containers
	- CI/CD pipelines
	- Kubernetes
	- Monitoring tools
	- Centralized logging
- **Higher Infrastructure Cost :** Running multiple services, databases, brokers, and monitoring tools can increase infrastructure cost compared to a monolith.
- **Distributed Failures :** Failures can happen due to:
	- Network issues
	- Timeout problems
	- Partial failures
	- Message duplication
	- These scenarios need extra handling and make the system more complicated.

---

## Why every service has its own database

In microservices, each service usually has its own database because the main goal is to keep services independent and loosely connected. Instead of multiple services directly using the same database tables, each service manages its own data.

### Service Independence

Suppose 3 services use the same database. In this case, the services become tightly connected. If the structure of a table changes, all 3 services may break or require changes.

With separate databases, each service team can safely modify their tables and deploy changes independently without affecting other services.

### Better Scalability

Different services can have different traffic levels. For example, a **Notification Service** may handle very high traffic, while an **Admin Service** may receive very little traffic.

Having separate databases allows us to scale only the required database and even choose different database types based on the service needs.

---

## How microservices maintain data consistency between services

In microservices, each service has its own database, so maintaining data consistency becomes a challenge. Since services do not directly update each other’s databases, they communicate using APIs or events.

### Event-Based Communication

When one service changes data, it publishes an event. Other services listen to that event and update their own data accordingly.

Example:  
If an **Order Service** creates an order, it can publish an `OrderCreated` event. The **Payment Service** and **Notification Service** can consume this event and perform their own actions.

This helps services stay synchronized without directly depending on each other.

### Eventual Consistency

In microservices, data may not become consistent immediately across all services. It may take a few seconds for all services to receive and process events.

This approach is called **Eventual Consistency**, where all services become consistent after some time instead of instantly.

### Distributed Transactions (Saga Pattern)

Sometimes multiple services must complete their operations successfully together.

Example:

- Order Service creates an order
- Payment Service processes payment
- Inventory Service reduces stock

If one step fails, previous successful steps may need to be rolled back using compensating actions.

This approach is commonly handled using the **Saga Pattern**.

### Message Brokers

Tools like **Apache Kafka** or **RabbitMQ** are commonly used for reliable communication between services. They help services exchange events asynchronously and reduce tight coupling.

### Compensation in Saga Pattern

In microservices, compensation means **undoing previously completed actions** when a later step fails.

Take this example:

1. Order Service creates an order
2. Payment Service processes payment
3. Inventory Service reduces stock

Now imagine the payment is successful, but Inventory Service fails because the item is out of stock.

At this point, the system should not keep the payment and order as successful. So previous actions are reversed using **compensating transactions**.

### Example Flow

#### Step 1 — Order Created

Order Service creates order with status `PENDING`.

#### Step 2 — Payment Successful

Payment Service deducts amount from customer account.

#### Step 3 — Inventory Failed

Inventory Service cannot reserve stock.

Now compensation starts.

### Compensation Actions

Since inventory failed:

- Payment Service triggers a **refund**
- Order Service changes order status to `CANCELLED`

So the system returns to a valid state even though some steps were already completed.

### Important Point

In distributed systems, we usually cannot rollback like a normal database transaction across all services.

Instead, every service should provide:

- a **main action**
- a **compensating action**

Example:

| Main Action    | Compensating Action |
| -------------- | ------------------- |
| Create Order   | Cancel Order        |
| Deduct Payment | Refund Payment      |
| Reserve Stock  | Release Stock       |

### How Services Coordinate

Usually services communicate using events through brokers like **Apache Kafka**.

Example:

- Inventory failure publishes `InventoryFailed`
- Payment Service listens and triggers refund
- Order Service listens and marks order cancelled 

This is how consistency is maintained without using a single distributed database transaction.

---

## What is Outbox Pattern?

The Outbox Pattern is used in microservices to reliably send events/messages after updating the database. It solves a very common problem in distributed systems where the database update succeeds, but the message publishing fails.

For example, suppose an Order Service does two operations:

1. Save order in database
2. Publish `OrderCreated` event to Kafka

Now imagine the order is successfully saved, but Kafka is temporarily down. In this case:

- Order exists in DB
- Other services never receive the event
- System becomes inconsistent

The Outbox Pattern solves this by storing the event in a separate `outbox` table inside the same database transaction as the business data.

So instead of:

- Save order
- Directly publish to Kafka

We do:

- Save order
- Save event in `outbox` table

Both happen in the same DB transaction. This means:

- Either both succeed
- Or both fail

After this, a separate background process continuously reads new records from the outbox table and publishes them to Kafka or RabbitMQ. Once publishing succeeds, the event is marked as processed.

This approach is reliable because even if Kafka is temporarily unavailable, the event is still safely stored in the database and can be retried later. No event is lost.

---
## What is Idempotency?

Idempotency means performing the same operation multiple times should still produce the same final result.

In simple words, even if the same request is sent again and again, the system should avoid duplicate processing.

Example:

Suppose a payment request is sent to Payment Service.

If the client does not receive a response because of network timeout, it may retry the same request. Without idempotency:

- Amount may get deducted twice
- Duplicate order may be created

With idempotency:

- First request is processed normally
- Duplicate requests are identified and ignored
- Same response can be returned again

A common way to implement this is using an **Idempotency Key**.

Example:

```text
Idempotency-Key: PAY123
```

When request comes:
- Service stores this key along with response/result
- If same key comes again, service does not process request again
- It returns previous result

This is very important in distributed systems because retries are very common due to:

- Network failures
- Timeout issues
- Message broker redelivery
- Client retries    

Example use cases:
- Payment processing
- Order creation
- Event consumers in Kafka
- APIs with retry mechanisms

In Kafka consumers, idempotency is commonly used because the same message may be delivered more than once. Consumer should ensure duplicate messages do not create duplicate records.

Example:

- `OrderCreated` event received twice
- Consumer checks if order already processed
- If yes, skips processing

This prevents duplicate operations and keeps data consistent.

---

