
# Garbage Collector 


Garbage collection in Java is the process using which Java programs perform automatic memory management. When Java programs running on the JVM, objects are created on the heap, which is a portion of memory dedicated to the program. Eventually, some objects will no longer be needed. The garbage collector finds these unused objects and deletes them to free up memory. The programmer does not need to mark objects to be deleted explicitly. 

The garbage collector scans at the dynamic memory areas for objects that are referenced and unreferenced. Unreferenced objects are identified and marked as ready for garbage collection. Marked objects are deleted and memory is compacted by moving the referenced objects together forming a contagious block on Heap.  This make it easier to allocate memory to new objects.

**Finalization**

Just before destroying an object, Garbage Collector calls `finalize()` method on the object to perform clean-up activities. Once `finalize()` method completes, Garbage Collector destroys that object. Based on our requirement, we can override `finalize()` method for performing our clean-up activities like closing connection from the database.

**Advantages of Garbage Collection in Java**

The advantages of Garbage Collection in Java are:
1. It makes java memory-efficient because the garbage collector removes the unreferenced objects from heap memory.
2. It is automatically done by the garbage collector(a part of JVM), so we don’t need extra effort.


# ZGC (Generational Collection)

## First, What Problem Are We Solving?

When you write a Java program, your code constantly creates objects in memory. These objects pile up in memory. But here's the thing — not all of them are needed forever. Some are used briefly and then abandoned. If Java never cleaned up these abandoned objects, your program would eventually run out of memory and crash.

So Java has an automatic cleaner called the Garbage Collector (GC) — it finds and deletes objects your program no longer needs.

**😬 So What's the Problem with Older Garbage Collectors?**

To clean up memory safely, older garbage collectors had to do something drastic — they would pause your entire program while cleaning.

Imagine you're using a banking app, and suddenly:

"*Sorry, the app is frozen for 500 milliseconds while we clean up memory...*"

For most apps, that's annoying. But for critical systems — like stock trading platforms, online games, hospital software — even a 200ms freeze is unacceptable. It can cost money or even lives.

This pause is called a "Stop The World" (STW) pause, and it was the core problem.

## What Does ZGC Do Differently?

ZGC's big idea is simple to state:

"Do the cleaning WHILE the program is still running — don't pause the program."

Instead of stopping your app to clean up, ZGC does almost all its work in the background, concurrently.

The result? Pauses drop from hundreds of milliseconds → under 1 millisecond. That's nearly invisible.

🧬 How Does ZGC Actually Pull This Off?
Three clever tricks make this possible:

- **Colored Pointers :** ZGC marks objects with hidden metadata (like color-coding them) to track which ones are being moved or cleaned — all without stopping the app.
- **Load Barriers :** Every time your code reads an object, ZGC sneaks in a tiny check: "Is this object in the middle of being moved? If yes, I'll give you the new location automatically." This happens so fast you don't notice it.
- **Generational Collection :** ZGC learned a key insight, most objects die young. (A temporary variable in a loop is created and forgotten almost instantly). So it now splits memory into two buckets:
	- Young Generation — new, short-lived objects → cleaned very frequently
	- Old Generation — long-lived objects → cleaned less often

This means ZGC doesn't waste time checking old, stable objects over and over. It focuses energy where the garbage actually is.


Before Generational ZGC, every cleanup cycle had to scan the entire heap — young objects AND old objects together.

**With generations:**

- 95%+ of garbage is typically found in the Young Generation
- ZGC can do quick, frequent Young GC cycles to catch short-lived objects fast
- The Old Generation is left alone most of the time — no wasted effort
- Overall, the GC does less work per cycle, so pauses stay tiny and throughput improves


Generational ZGC stops wasting time scanning long-lived objects — it focuses cleanup energy on the young, short-lived objects where almost all the garbage actually is, making the whole process faster and cheaper.

