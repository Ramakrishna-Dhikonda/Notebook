The Map interface in Java is a powerful data structure that allows us to store and manipulate data in the form of key and value pairs. It provides an efficient way to associate values with unique keys and offers various methods for accessing, inserting, and removing elements. Java offers several map implementations, each with it’s own strength and weakness. They are `HashMap` , `LinkedHashMap` , `TreeMap`  and `ConcurrentHashMap`.

# HashTable

HashTable in Java is a legacy implementation of Map interface used for storing data in the form of `Key - Value` pairs similar to HashMap, but with some important differences in behaviour and usage.

One important characteristic of `Hashtable` is that it is **synchronized by default**, meaning it is thread-safe. All its methods are synchronized, so multiple threads can access it safely without causing data inconsistency. However, this built-in synchronization also makes it **slower** compared to newer alternatives like `HashMap`, which is not synchronized. Due to this performance overhead and its legacy design, `Hashtable` is rarely used in modern applications.

Another key difference is that `Hashtable` **does not allow null keys or null values**. If you try to insert a null key or value, it throws a `NullPointerException`. This behavior is different from `HashMap`, which allows one null key and multiple null values. Apart from this, `Hashtable` maintains no insertion order, meaning elements are stored based on hashing rather than the order they were added.

## HashMap

Java HashMap is the basic implementation of Map interface of Java. It is used to store the data in the form of `Key - Value` pairs. We can use key’s to access the corresponding Values. In Java HashMap we can store one `Null` key and any number of `Null` values. Java HashMap doesn’t allow to store duplicate keys, If we try to do it then the value associated with it will be replaced by the new value. 

**Internal Working :** HashMap uses a hashing algorithm to store data. When you add an element using the `put` method, a hash code is generated for the provided key. The index is then calculated by applying a bitwise AND operation with the current capacity, ensuring the index remains within bounds.

Sometime, same Hash Code will be generated for multiple keys, which is called as ***Hashing Collision***. In such cases, HashMap stores the entries in a linked list data structure, using internally created Node objects in the same Hash Bucket.

Starting from Java 8, if the number of entries in a bucket exceeds the threshold (default is 8), the LinkedList is converted into a Red-Black Tree for faster lookups (O(log n) instead of O(n)). In this tree structure, smaller values are stored on the left and larger values on the right within `TreeNode` objects.

Note that when nodes in a bucket reduced to less than _UNTREEIFY_THRESHOLD_ the _Tree_ again converts to _LinkedList_. This helps balance performance with memory usage because _TreeNodes_ takes more memory than _Map.Entry_ instances. So **_Map_ uses _Tree_ only when there is a considerable performance gain in exchange for memory wastage**.

**HashMap is not Synchronized.** When multiple threads accessing the map and one tried to modify the data then a `ConcurrentModificationException` will be thrown.

# Linked HashMap


The `LinkedHashMap` in Java works similar to a `HashMap`, but the key difference is that `LinkedHashMap` maintains the insertion order, whereas `HashMap` does not guarantee any specific order.

`LinkedHashMap` preserves insertion order by using a doubly-linked list–based data structure that maintained alongside the HashTable. Each entry is connected to the next and previous entries in the map, regardless of where they are stored in the hash table.

Like a regular `HashMap`, `LinkedHashMap` stores data in hash buckets using a hashing mechanism to determine the bucket index. However, to maintain insertion order, each new entry is appended to the end of a globally maintained doubly-linked list. Each node in this list contains `before` and `after` references, which link the previous and next entries to preserve the sequence.

This means the hash table handles the **lookup location**, while the doubly-linked list handles the **sequence order**.

When you request an iterator to traverse the map (for example, using a `for-each` loop or calling `entrySet().iterator()`):

- The iterator ignores the structure of the hash table buckets entirely.
- Instead, it starts at the `head` of the global doubly-linked list and follows the `after` pointers from one entry to the next until it reaches the `tail`.

Because the list is constructed sequentially during insertion, following these links guarantees that elements are accessed in the exact order they were originally added to the map.

# ConcurrentHashMap

As we have seen above the HashMap is used for storing data in the form of key-value pairs. If we use this HashMap to store the data that may be accessed by multiple threads we will end up with `ConcurrentModificationException`.  You may think that we can still use HashMap by synchronizing it externally using `Collections.synchronizedMap(new HashMap<>())` But it's like putting the data in a house and allowing only one thread at a time to access. One-In & One-Out. 

To overcome this issue `ConcurrentHashMap` was introduced. Concurrent HashMap works in such a way that instead of locking complete house, let's restrict access at room level. So multiple rooms can be accessed at a time by multiple threads without disturbing each other. 

## Conclusion

`ConcurrentHashMap` works very much similar HashMap except that while HashMap doesn't allow multiples thread to modify the map concurrently, the `ConcurrentHashMap` allows this behavior. This is achieved by dividing the internally created Hash buckets in segments. So instead of locking complete Hash bucket array, here only each bucket maintains their own lock allowing multiple threads to access multiple buckets concurrently. 

Think of `ConcurrentHashMap` as a **large cabinet made of many drawers**, not one big box.

Instead of locking the _entire cabinet_ when someone wants to change something, it locks **only the drawer that’s being changed** — and sometimes not even that. Let’s break it down.

A regular `HashMap` also uses buckets, but `ConcurrentHashMap` uses them in a smarter way:
- Each key goes into one specific bucket.
- Threads working on **different buckets** don’t interfere with each other.
- Result Many threads can work in parallel.
- When a thread just wants to **read**, it doesn't lock anything. It simply looks at the bucket and reads the value.
- When a thread wants to insert/update/delete: It **locks only the tiny bucket** (a node or small part), not the whole map. No other threads are blocked except the ones touching the exact same bucket. Imagine 100 people accessing 100 drawers. Only 1 drawer is locked; the other 99 are still open.

# Tree Map

TreeMap is implementation of java Map interface that stores data in the form of key-value pairs. `TreeMap` internally uses a Red-Black Tree, which is a self-balancing binary search tree. Because of this, whenever you insert elements into a `TreeMap`, they are automatically arranged in **ascending order** based on the keys, instead of insertion order like `LinkedHashMap` or random order like `HashMap`.

For example, if you insert keys `3`, `1`, and `2` into a `TreeMap`, it will automatically store them as `1, 2, 3`. This sorting happens either using the **natural ordering** of keys (like numbers or strings) or using a **Comparator** that you provide. Due to this tree-based structure, operations like `put()`, `get()`, and `remove()` take **O(log n)** time, which is slower than `HashMap` but gives you sorted data.

Another important behavior is that `TreeMap` **does not allow null keys**, because sorting comparisons cannot be done with null values. However, it **allows multiple null values**. Also, `TreeMap` is **not synchronized**, meaning it is not thread-safe by default. If multiple threads access it, you must synchronize it manually or use `ConcurrentSkipListMap`.

## Self-Balancing Binary Search Tree

A self-balancing binary search tree is a data structure that automatically maintains a balanced structure while storing elements in a sorted manner. It combines the efficient searching of a binary search tree with the self-adjusting mechanism that ensures the tree remains balanced.

In a binary search tree, each node can have at most two child nodes: a left child and a right child. The elements are arranged in such a way that the value of any node's left child is smaller, and the value of its right child is greater. This allows for fast searching by comparing values and moving down the tree accordingly.

However, over time, the initial balance of the tree may be disrupted due to insertions or deletions, resulting in an inefficient and skewed structure. This is where self-balancing binary search trees come into play. They automatically make adjustments after each insertion or deletion, ensuring that the tree remains balanced.

By employing different balancing techniques, such as rotations and re-coloring, self-balancing binary search trees distribute the elements in a way that guarantees a relatively equal number of elements on both sides of each node. As a result, the tree's height remains logarithmic, which ensures efficient searching, insertion, and deletion operations.

Some popular self-balancing binary search tree algorithms include the AVL tree, Red-Black tree, and Splay tree. Each algorithm has its own unique rules and operation strategies to maintain balance and optimize performance.
