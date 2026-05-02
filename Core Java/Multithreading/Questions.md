## What is `ConcurrentModificationException`?

**`ConcurrentModificationException`** is a runtime exception in Java that occurs when a collection is **modified while it’s being iterated**. For example:

```Java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3));

for (Integer i : list) {
    if (i == 2) {
        list.remove(i); // ❌ causes ConcurrentModificationException
    }
}
```

Internally collections tract modifications using a counter called `modCount`. The `modCount` changes whenever there is a structural modification to the collection, like adding or removing elements. When you create an iterator, it stores the current `modCount` as  `expectedModCount`. When you start iterating, the iterator compares the `expectedModCount` with `modCount`. If it doesn't match, it throws this exception to prevent unpredictable behaviour.

To fix this, you should use an **Iterator** and remove elements using its `remove()` method:

```Java
Iterator<Integer> it = list.iterator();

while (it.hasNext()) {
    if (it.next() == 2) {
        it.remove(); // ✅ safe
    }
}
```

---

## How do you make a class Thread Safe

Thread safety problems arise when **multiple threads access and modify shared data at the same time without proper synchronization**.

This typically happens when you have a **shared mutable resource**, like a variable, object, or collection, and more than one thread is reading or writing to it concurrently. Since threads can execute in any order, the final result becomes unpredictable.

For Example:
```Java
public class TicketBookingService {
    private int availableSeats;
    private final List<String> bookedUsers = new ArrayList<>();

    public TicketBookingService(int totalSeats) {
        this.availableSeats = totalSeats;
    }

    // BROKEN: This entire method is a race condition waiting to happen
    public boolean bookTicket(String userId) {

        // Thread A checks: availableSeats = 1, so it passes ✓
        // Thread B checks: availableSeats = 1, so it ALSO passes ✓  ← sneaks in here!
        if (availableSeats <= 0) {
            return false; // No seats left
        }

        // Thread A decrements: availableSeats becomes 0
        // Thread B decrements: availableSeats becomes -1  ← DISASTER
        availableSeats--;

        bookedUsers.add(userId); // ArrayList itself is not thread-safe!
        System.out.println("Seat booked for: " + userId);
        return true;
    }

    public int getAvailableSeats() {
        return availableSeats; // May return stale value from CPU cache
    }
}
```

Run it:
```Java
public class Main {  
    public static void main(String[] args) {  
        TicketBookingService service = new TicketBookingService(100);  
        ExecutorService executorService = Executors.newFixedThreadPool(30);  
        IntStream.rangeClosed(0, 200)  
                .forEach(num -> {  
                    executorService.submit(() -> {  
                        service.bookSeat("User-" + num);  
                        System.out.println(service.getAvailableSeats());  
                    });  
                });  
    }  
}
```


Let’s fix it step by step, we are going to lock entire method using `synchronized`:
```Java
import java.util.*;

public class TicketBookingService {
    private int availableSeats;
    private final List<String> bookedUsers = new ArrayList<>();

    public TicketBookingService(int totalSeats) {
        this.availableSeats = totalSeats;
    }

    // synchronized ensures the entire check-then-act is atomic.
    // Only one thread can execute this at a time — others wait in line.
    public synchronized boolean bookTicket(String userId) {

        // Now this check is safe: no other thread can modify availableSeats
        // between this check and the decrement below.
        if (availableSeats <= 0) {
            System.out.println("Sorry " + userId + ", no seats left!");
            return false;
        }

        availableSeats--;
        bookedUsers.add(userId); // Safe now because we're inside a synchronized block
        System.out.println("Seat booked for: " + userId + " | Remaining: " + availableSeats);
        return true;
    }

    // Must also be synchronized! Without it, a thread could read
    // a stale value of availableSeats from its own CPU cache.
    public synchronized int getAvailableSeats() {
        return availableSeats;
    }

    public synchronized List<String> getBookedUsers() {
        // Return a copy to prevent the caller from modifying our internal list
        return new ArrayList<>(bookedUsers);
    }
}
```

Or we can use ReetrantLock: 

```Java
import java.util.*;
import java.util.concurrent.locks.*;
import java.util.concurrent.TimeUnit;

public class TicketBookingService {
    private int availableSeats;
    private final List<String> bookedUsers = new ArrayList<>();
    
    // Fair lock: threads acquire the lock in the order they requested it.
    // This prevents a power user from repeatedly jumping the queue.
    private final ReentrantLock lock = new ReentrantLock(true);

    public TicketBookingService(int totalSeats) {
        this.availableSeats = totalSeats;
    }

    public boolean bookTicket(String userId) {
        try {
            // Try to acquire the lock, but give up after 2 seconds.
            // This is the killer feature over synchronized — we're not stuck forever.
            boolean acquiredLock = lock.tryLock(2, TimeUnit.SECONDS);

            if (!acquiredLock) {
                // The system is too busy right now — give the user a clean response
                System.out.println(userId + ": Server busy, please try again.");
                return false;
            }

            // Lock acquired — now we are the only thread in this critical section
            try {
                if (availableSeats <= 0) {
                    System.out.println("Sorry " + userId + ", tickets sold out!");
                    return false;
                }
                availableSeats--;
                bookedUsers.add(userId);
                System.out.println("Booked for: " + userId + 
                                   " | Remaining seats: " + availableSeats);
                return true;
            } finally {
                lock.unlock(); // ALWAYS in a finally block — even if an exception occurs
            }
        } catch (InterruptedException e) {
            // The thread was interrupted while waiting for the lock
            Thread.currentThread().interrupt(); // Restore the interrupt flag
            return false;
        }
    }

    // Cancellation: a user wants to free up their seat
    public boolean cancelBooking(String userId) {
        lock.lock();
        try {
            if (bookedUsers.remove(userId)) { // Returns true if the user was found
                availableSeats++;
                System.out.println("Cancellation confirmed for: " + userId);
                return true;
            }
            return false;
        } finally {
            lock.unlock();
        }
    }

    public int getAvailableSeats() {
        lock.lock();
        try {
            return availableSeats;
        } finally {
            lock.unlock();
        }
    }
}
```
