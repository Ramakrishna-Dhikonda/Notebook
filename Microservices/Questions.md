# Advantages & Disadvantages

## Advantages of Microservices

- **Independent Deployment :** Since services are independent, each service can be developed, tested, and deployed separately without affecting other services. This allows teams to release new features, bug fixes, or updates much faster without waiting for the entire application deployment.
    
- **Better Scalability :** In microservices, only the services with high traffic or heavy load need to be scaled instead of scaling the entire application. For example, a Notification Service may require many instances because it handles thousands of messages, while an Admin Service may need only a few instances since it is used by limited users.
    
- **Technology Flexibility :** Since services are independent, each service can use the technology that best fits its requirement. For example, one service can be developed using Java, another service can use Python or Node.js, and services can even use different databases depending on their use case.
    
- **Fault Isolation :** If one service fails, the failure may not affect the entire application. Other services can continue functioning normally. For example, even if the Notification Service goes down, the Order Service may still continue processing customer orders successfully.
    
- **Smaller and Easier Codebase :** Each service focuses only on a single business responsibility, which keeps the codebase smaller and more manageable. This makes the application easier to understand, maintain, debug, and enhance over time.
    
- **Team Independence :** Different teams can work on different services independently without having too much dependency on other teams. This improves development speed because teams can build, test, and deploy their own services without waiting for changes from other teams.

## Disadvantages of Microservices

- **Increased Complexity :** Since the application is split into many independent services, managing the overall system becomes much more complex compared to a monolithic application. Developers need to handle things like service-to-service communication, API gateways, load balancing, service discovery, monitoring, and distributed logging, which adds additional operational complexity.
    
- **Data Consistency Challenges :** Since each microservice usually maintains its own database, keeping data consistent across multiple services becomes difficult. Unlike monolithic applications where a single database transaction can handle consistency, microservices often use approaches like events, message brokers, Saga Pattern, and eventual consistency to manage distributed data updates.
    
- **Network Communication Overhead :** In microservices, services communicate over network calls using technologies like REST, Kafka, or gRPC. Network communication is slower and less reliable compared to direct method calls inside a monolithic application, which can introduce latency, network failures, and timeout issues.
    
- **Difficult Debugging :** Debugging becomes more challenging because a single user request may pass through multiple services before completing. Tracing the complete request flow, identifying failures, and analyzing logs across many services can become difficult without proper distributed tracing and centralized logging systems.
    
- **Deployment and DevOps Effort :** Microservices require strong DevOps practices and infrastructure management. Teams usually need containers, CI/CD pipelines, Kubernetes, monitoring tools, and centralized logging systems to manage deployments and operations efficiently. Setting up and maintaining these tools requires additional effort and expertise.
    
- **Higher Infrastructure Cost :** Since multiple services, databases, message brokers, monitoring systems, and supporting tools need to run independently, infrastructure cost can become much higher compared to a monolithic application.
    
- **Distributed Failures :** In distributed systems, failures can occur due to network issues, timeout problems, partial failures, or message duplication. These problems do not usually exist inside a monolithic application to the same extent. Microservices need additional handling mechanisms like retries, circuit breakers, idempotency, and dead letter queues to manage such failures properly, which increases system complexity.

---

# Why every service has it's own database

In microservices, each service usually has its own database because the main goal is to keep services independent and loosely coupled. Instead of multiple services directly using the same database tables, each service manages its own data.

Let's say 3 services are using the same database. In this case, the services becomes tightly coupled and if the structure of a table changes, all 3 services may break or require changes. Because of this dependency, teams cannot freely modify or deploy their services independently. 

But when each service has its own database:
- Each service controls its own schema
- Table structures can be modified independently
- One service changes will not directly affect other services
- Services can even choose different database types based on their requirements

Different services can have different traffic levels. For example, a **Notification Service** may handle very high traffic, while an **Admin Service** may receive very little traffic. Having separate databases allows us to scale only the required database and even choose different database types based on the service needs.

---
# How microservices maintain data consistency between services

As we discussed earlier, in microservices each service has its own database, so maintaining data consistency becomes a challenge. Since services do not directly update each other’s databases, they communicate using APIs or events.

## Event-Based Communication

When one service changes data, it publishes an event. Other services listen to that event and update their own data accordingly. For example, if an **Order Service** creates an order, it can publish an `OrderCreated` event. The **Payment Service** and **Notification Service** can consume this event and perform their own actions. This helps services stay synchronized without directly depending on each other.

## Eventual Consistency

In microservices, data may not become consistent immediately across all services. It may take a few seconds for all services to receive and process events. This approach is called **Eventual Consistency**, where all services become consistent after some time instead of instantly.

## Distributed Transactions (Saga Pattern)

Sometimes multiple services must complete their operations successfully together.

Example:

- Order Service creates an order
- Payment Service processes payment
- Inventory Service reduces stock

If one step fails, previous successful steps may need to be rolled back using compensating actions. This approach is commonly handled using the **Saga Pattern**.

### Compensation in Saga Pattern

In microservices, compensation means **undoing previously completed actions** when a later step fails.

Take this example:

1. Order Service creates an order
2. Payment Service processes payment
3. Inventory Service reduces stock

Now imagine the payment is successful, but Inventory Service fails because the item is out of stock. At this point, the system should not keep the payment and order as successful. So previous actions are reversed using **compensating transactions**.

### Example Flow

**Step 1 — Order Created :** First, the Order Service creates a new order in the system with status as `PENDING`. This means the order request has been received, but the complete process is not finished yet.

**Step 2 — Payment Successful :** Next, the Payment Service processes the payment and deducts the amount from the customer’s account successfully. At this point, payment is completed, and the system moves to the next step.

**Step 3 — Inventory Failed :** Now the Inventory Service tries to reserve the required product stock. But suppose the product is out of stock or inventory reservation fails for some reason.

At this stage, we already completed some previous operations:

- Order was created    
- Payment was deducted

But the overall business transaction cannot be completed because inventory reservation failed.

So the system starts **compensation actions** to undo the previously completed operations and bring the system back to a consistent state.

### Compensation Actions

Since inventory reservation failed:

- The Payment Service triggers a refund and returns the deducted amount back to the customer.    
- The Order Service updates the order status from `PENDING` to `CANCELLED`.

This process is called **compensation** in distributed transactions or Saga Pattern.

The main idea is:

> Instead of rolling back everything like a single database transaction, microservices perform separate reverse actions to undo completed steps.

This helps the system return to a valid and consistent state even though some services had already completed their operations successfully.

### Important Point

In distributed systems, we usually cannot rollback like a normal database transaction across all services. Instead, every service should provide, a **main action** & a **compensating action**

Example:

| Main Action    | Compensating Action |
| -------------- | ------------------- |
| Create Order   | Cancel Order        |
| Deduct Payment | Refund Payment      |
| Reserve Stock  | Release Stock       |

This is how consistency is maintained without using a single distributed database transaction.

---

# What is Outbox Pattern?

The Outbox Pattern is used in microservices to reliably send events/messages after updating the database. It solves a very common problem in distributed systems where the database update succeeds, but the message publishing fails.

For example, suppose an Order Service does two operations:

1. Save order in database
2. Publish `OrderCreated` event to Kafka

Now imagine the order is successfully saved, but Kafka is temporarily down. In this case:

- Order exists in DB
- Other services never receive the event
- System becomes inconsistent

The **Outbox Pattern** solves this by storing the event in a separate `outbox` table inside the same database transaction as the business data.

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
# What is Idempotency?

**Idempotency** means performing the same operation multiple times should still produce the same final result. In simple words, even if the same request is sent again and again, the system should avoid duplicate processing.

Example:

Suppose a payment request is sent to Payment Service. If the client does not receive a response because of network timeout, it may retry the same request. 

Without idempotency:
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


