
## What is `Volatile`

When multiple threads access a shared variable **without `volatile`**, each thread may, Read from its **own CPU cache (working memory)**, not from the **main memory**. So updates made by one thread might **never be seen by others**. 

When a variable is declared as `volatile`, any update made by one thread is immediately visible to all other threads, preventing them from working with stale cached values. It also guarantees that the **read and write operations are not reordered** by the JVM or CPU, preserving execution order for that variable. However, `volatile` does **not provide atomicity**, meaning it cannot safely handle compound operations like increments (`count++`). It is best suited for simple flags or status indicators where one thread updates a value and others just read it.

The `volatile` keyword in Java is used to ensure **visibility of changes to a variable across multiple threads**.

