# How does Kafka prevent duplicate messages in a Producer retry scenario ?

Kafka prevents duplicate messages in a producer retry scenario by using **idempotent producers**. Each producer is assigned a unique **Producer ID (PID)**, and every record sent to a partition carries an increasing **sequence number**. The broker tracks the last sequence number received for each producer and partition. If a retry occurs due to a network issue or timeout, the retried record is sent with the same sequence number, and the broker detects it as a duplicate and safely ignores it. This mechanism ensures **exactly-once delivery at the producer level** even when retries happen, without requiring any special logic from the application.

# How does Kafka handles Leader failure, and what happens to in-flight messages ?

When Kafka is running normally, **each partition has exactly one leader** and zero or more followers. All producers write to the leader, and all consumers read from the leader. Followers simply replicate what the leader writes. This design is intentional: it keeps ordering simple and throughput high.

Now consider what happens when the **leader broker suddenly fails** (crash, network loss, disk failure).

Kafka does **not** stop the cluster. Instead, it relies on the fact that followers already have copies of the data.

At any moment, Kafka maintains a special set called the **ISR (In-Sync Replicas)**. These are follower replicas that are fully caught up with the leader. When the leader goes down, Kafka immediately elects **one replica from the ISR as the new leader**. This election is automatic and typically completes in a few seconds.

Once the new leader is elected, producers and consumers transparently reconnect and continue working. From the application’s point of view, there may be a short pause, but no manual recovery is required.

Now the important part: **what happens to in-flight messages?**

To understand this, you need to think about **when Kafka considers a message “written.”**

When a producer sends a message, three stages exist:

1. The message is sent over the network
2. The leader appends it to its log
3. The message is replicated to followers

Whether a message survives a leader failure depends on **how far it reached before the failure** and on the producer’s acknowledgment setting (`acks`).

If the leader **crashes before writing the message to disk**, that message never officially existed in Kafka. It is lost, and the producer will usually retry sending it.

If the leader **writes the message to its own log but crashes before followers replicate it**, the outcome depends on configuration.  
If Kafka is configured to elect leaders **only from the ISR**, and the message was not replicated to ISR members, that message is discarded during leader election. Kafka chooses consistency over partial data.

If the message **was written to the leader and replicated to ISR replicas**, it is completely safe. When a follower becomes the new leader, the message is already there and continues to be available to consumers.

With this setup, Kafka will only acknowledge a write **after multiple brokers have the data**, guaranteeing that a single leader failure cannot cause data loss.



# How does Kafka handles backpressure when consumers lag behind ?

Kafka is built on the assumption that **producers and consumers run at different speeds**. Consumers may slow down due to heavy processing, downstream outages, or scaling issues. If Kafka tried to push data to consumers, slow consumers would immediately cause the entire system to stall. To avoid this, Kafka uses a **pull-based model**: consumers ask Kafka for data only when they are ready.

When consumers fall behind, Kafka does not apply backpressure directly to producers. Instead, messages continue to be written to the partition logs. Kafka’s log-based storage acts as a **durable buffer**, allowing producers to keep operating at full speed while consumers lag. This is the first and most important form of backpressure handling: **decoupling producer speed from consumer speed using disk**.

So the important distinction is this:  
Kafka does **not** push back on producers just because consumers are slow. Kafka allows consumers to lag, buffers data on disk, and lets consumers catch up at their own pace. Only when cluster safety is at risk does Kafka apply throttling or reject requests.


# How does Kafka handle message ordering?

Kafka guarantees **ordering only within a partition** because this is the only way it can scale while remaining fast and fault-tolerant.

In Kafka, a topic is split into partitions, and **each partition is a single, append-only log**. When a producer sends messages to a specific partition, Kafka appends them sequentially to the end of that log. Because there is only one writer per partition leader at any moment, Kafka can guarantee that messages are stored in **exactly the order they arrive**. A consumer reading from that partition will always read messages in that same order, one offset after another.

# How does a Kafka producer decide which partition to write to ?

When a producer sends a message to a topic, it must choose **one partition** of that topic. This choice happens **inside the producer**, before the message ever reaches Kafka brokers.

The first thing Kafka checks is **whether the message has a key**.

1. If a **key is provided**, Kafka applies a hash function to that key. The hash result is mapped to one of the available partitions. The important property here is consistency: **the same key always maps to the same partition**, as long as the number of partitions doesn’t change. This is how Kafka preserves ordering for related messages. All events for the same entity (for example, a user ID or order ID) go to the same partition and are written in order.
2. If **no key is provided**, the producer uses a default partitioning strategy that distributes messages **evenly across partitions**.
3. Kafka also allows **custom partitioners**. A producer can implement its own logic to decide partitions based on business rules, message content, geography, priority, or any other requirement. This is used when default hashing or round-robin behavior does not fit the use case.


So the decision flow is simple but powerful:

- **Key present** → hash(key) → specific partition → ordering guaranteed
- **No key** → balanced distribution → higher throughput
- **Custom partitioner** → application-controlled routing