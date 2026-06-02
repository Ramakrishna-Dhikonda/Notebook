`wait()` in Java is used for **thread communication**. It allows one thread to pause execution and release the lock it holds, so another thread can perform some work and later wake it up using `notify()` or `notifyAll()`.

The important thing to understand is that `wait()` is not about delaying a thread like `Thread.sleep()`. It is about **coordination between threads**.

A thread can call `wait()` only inside a synchronized block or synchronized method because it works with an object's monitor lock.

Example:

```java
class SharedResource {
    private boolean dataReady = false;

    public synchronized void produce() {
        System.out.println("Producing data...");

        dataReady = true;

        notify(); // wakes up waiting thread
    }

    public synchronized void consume() {
        while (!dataReady) {
            try {
                System.out.println("Waiting for data...");
                wait(); // releases lock and waits
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        System.out.println("Consuming data...");
    }
}

public class Main {
    public static void main(String[] args) {

        SharedResource resource = new SharedResource();

        Thread consumer = new Thread(() -> {
            resource.consume();
        });

        Thread producer = new Thread(() -> {
            try {
                Thread.sleep(2000);
            } catch (Exception e) {
            }

            resource.produce();
        });

        consumer.start();
        producer.start();
    }
}
```

Flow of execution:

1. Consumer thread enters `consume()`
2. `dataReady` is false
3. Consumer calls `wait()`
4. Consumer releases the object lock and goes into waiting state
5. Producer enters `produce()`
6. Producer sets `dataReady = true`
7. Producer calls `notify()`
8. Waiting consumer wakes up and continues execution

One very important interview point:

- `wait()` belongs to `Object` class
- `sleep()` belongs to `Thread` class

Another important difference:

|wait()|sleep()|
|---|---|
|Releases lock|Does not release lock|
|Used for inter-thread communication|Used for pause/delay|
|Needs synchronized block|Does not need synchronized|

Also, always prefer using `wait()` inside a `while` loop instead of `if` because of something called **spurious wakeup**.

Correct pattern:

```java
while(conditionNotMet) {
    wait();
}
```

not:

```java
if(conditionNotMet) {
    wait();
}
```

In modern Java applications, low-level `wait()`/`notify()` is less commonly used directly because higher-level concurrency utilities from `java.util.concurrent` like:

- `BlockingQueue`
- `CountDownLatch`
- `Semaphore`
- `CompletableFuture`

are safer and easier to maintain. But understanding `wait()` is still important because it explains the foundation of Java thread communication internally.