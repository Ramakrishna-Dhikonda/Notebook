`CountDownLatch` in Java is a synchronization utility from `java.util.concurrent` used when one or more threads need to wait until some set of operations are completed by other threads.

Think of it like a gate.

- The latch starts with a count.
- Worker threads finish their task and decrease the count using `countDown()`.
- Waiting threads call `await()` and stay blocked until the count reaches 0.
- Once the count becomes 0, the gate opens and all waiting threads continue.

Simple example:

```java
import java.util.concurrent.CountDownLatch;

public class Main {

    public static void main(String[] args) throws Exception {

        CountDownLatch latch = new CountDownLatch(3);

        Runnable worker = () -> {
            System.out.println(Thread.currentThread().getName() + " working");

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            System.out.println(Thread.currentThread().getName() + " done");

            latch.countDown(); // reduce count
        };

        new Thread(worker, "T1").start();
        new Thread(worker, "T2").start();
        new Thread(worker, "T3").start();

        System.out.println("Main thread waiting");

        latch.await(); // waits until count becomes 0

        System.out.println("All workers completed");
    }
}
```


Important interview point:

A `CountDownLatch` is one-time use only. Once the count reaches 0, it cannot be reset.

That is the major difference from `CyclicBarrier`.

- `CountDownLatch` → one-time synchronization    
- `CyclicBarrier` → reusable synchronization point

Common real-world uses:

- Waiting for multiple microservice calls to finish
- Waiting for application startup tasks
- Parallel data loading
- Integration testing where main test waits for background threads

Internally it uses AQS (AbstractQueuedSynchronizer), which manages thread waiting and signaling efficiently.