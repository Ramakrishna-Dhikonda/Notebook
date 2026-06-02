
# Introduction to Java Memory model

The Java memory model divides runtime memory into two primary regions — the **Stack** and the **Heap** — each with a distinct purpose, lifecycle, and access pattern. Here's a visual breakdown:

**Stack**

Every thread gets its own stack. 

When a method is called, a new *frame* is pushed onto it containing local variables, primitive values (`int`, `boolean`, `double`, etc.), and *references* to objects (not the objects themselves). 

When the method returns, the frame is popped and that memory is instantly reclaimed — no garbage collector needed. This makes the stack very fast but also strictly size-limited (breach it → `StackOverflowError`).

**Heap**

All object instances live here, shared across every thread. When you write `new Person("Alice")`, the `Person` object lands on the heap. The *variable* `person` (which is just a pointer/reference) lives on the stack inside whatever frame declared it.

The heap is subdivided into generations based on object age:
- **Eden** — where brand-new objects are born.
- **Survivor (S0/S1)** — objects that survive a Minor GC move here, bouncing between S0 and S1.
- **Old Generation** — long-lived objects graduate here; cleaned less frequently by a Major GC.
- **Metaspace** (Java 8+, replaced PermGen) — class definitions and metadata live in native memory here, not in the heap proper.



# Version 2

Internally Java memory is divided into 3 key areas, **Heap**, **Stack**, and **Metaspace**. Each one has a different purpose and lifecycle.

The **Heap** is the memory area where **objects and instance variables** are stored. Whenever you create an object using `new`, the memory for that object is allocated in the heap. This memory is **shared among all threads**, and it is managed by the **Garbage Collector**, which automatically removes objects that are no longer referenced. Since heap memory is shared and dynamically managed, it is generally larger than stack memory but slightly slower to access. For example, when you write `User u = new User();`, the `User` object is created in heap memory, while the reference `u` is stored elsewhere.

The **Stack** is used for **method calls and local variables**. Each thread has its own stack, so it is **thread-safe by default**. When a method is called, a new **stack frame** is created, and it stores local variables, method parameters, and references to objects. Once the method finishes execution, the stack frame is removed automatically. Stack memory is very fast but limited in size. For example, in `int x = 10; User u = new User();`, the variable `x` and reference `u` are stored in the stack, while the actual `User` object is in the heap.

The **Metaspace** stores **class-level metadata**, such as class structure, method definitions, static variables, and runtime constant pool. This area was called **PermGen (Permanent Generation)** before Java 8, but it was replaced with Metaspace. Unlike heap, Metaspace uses **native memory** and grows dynamically as needed. Whenever a class is loaded by the class loader, its metadata is placed in Metaspace. For example, when the JVM loads a `User` class, its fields, methods, and static members are stored in Metaspace.

To summarize the flow: when a Java program runs, **class definitions go to Metaspace**, **objects go to Heap**, and **method calls with local variables go to Stack**. The stack holds references pointing to heap objects, and when those references disappear, the garbage collector cleans up the heap memory automatically.