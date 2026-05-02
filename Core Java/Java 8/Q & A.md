
**Explain the difference between `map()`, `flatMap()`, and `filter()`.**

In Java Streams, `map()`, `flatMap()`, and `filter()` are **intermediate operations** used to transform or select data. The `map()` method transforms each element into another value. For example, converting a list of strings to uppercase or extracting a field from objects. It performs **one-to-one mapping**, meaning one input produces one output. The `filter()` method is used to **remove elements** based on a condition. It takes a `Predicate` and keeps only elements that match the condition. In contrast, `flatMap()` is used when each element produces **multiple values** (like a list inside a list), and it **flattens** them into a single stream. So `map()` returns `Stream<T> -> Stream<R>`, while `flatMap()` returns `Stream<T> -> Stream<Stream<R>>` but flattens to `Stream<R>`.


---

**What is a `Collector`? How do you write a custom one**