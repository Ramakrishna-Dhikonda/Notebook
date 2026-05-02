# Introduction

The **Singleton** pattern is a creational design pattern that ensures a class has **only one instance** throughout the application's lifetime while providing a global access point to it.

**In simple words**
The Singleton pattern is used when you want **only one instance of a class** in the entire application and you want everyone to use that same instance.

Instead of allowing multiple objects to be created using `new`, you restrict the constructor and provide a single method like `getInstance()` to access it. So whenever someone needs that object, they always get the same one.

It solves the problem of having multiple instances for things that should be shared, like configuration, logging, or connection managers. If multiple instances are created, it can lead to inconsistent data or unnecessary resource usage, so Singleton ensures controlled and consistent access.

```Java
public class Singleton {

    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) { // first check
            synchronized (Singleton.class) {
                if (instance == null) { // second check
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

This is called Double-Checked Locking.
- volatile ensures visibility across threads
- `synchronized` ensures only one thread creates the instance
- Double check avoids performance overhead after initialization.