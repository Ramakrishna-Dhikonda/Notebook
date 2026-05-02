
## Fail-Fast vs Fail-Safe Iterators

Fail-fast and fail-safe describe how Java collections behave when they are **modified during iteration**.

Fail-fast iterators (like those from `ArrayList`, `HashMap`, etc.) immediately throw a `ConcurrentModificationException` if they detect that the collection has been structurally modified after the iterator was created. They internally track a value like `modCount`, and if it changes during iteration, they fail quickly instead of continuing with unpredictable behavior. This helps catch bugs early. For example, if you remove an element directly from a list while looping over it, the iterator will fail fast and throw an exception.

Fail-safe iterators (like those from `CopyOnWriteArrayList` or `ConcurrentHashMap`) do not throw exceptions when the collection is modified during iteration. Instead, they work on a **separate copy or snapshot** of the collection. So even if the original collection changes, the iteration continues safely, but it may not reflect the latest updates.

