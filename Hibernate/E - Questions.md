## Lazy vs Eager Loading

Lazy and Eager loading in Hibernate define **when related data is fetched from the database**. 

In Lazy loading, the associated data is not loaded immediately when the main entity is fetched. Instead, Hibernate loads it only when you actually access that data in your code. For example, if you fetch a User, only the user data is loaded initially, and related data like orders will be fetched only when you call something like `user.getOrders()`. This helps improve performance because unnecessary data is not loaded.

In contrast, Eager loading means that related data is fetched immediately along with the main entity. So when you load a User, Hibernate will also load all associated data like orders at the same time. While this can be useful when you always need the related data, it can also lead to performance issues if large or unnecessary data is fetched.

In practice, Lazy loading is preferred as the default because it optimizes performance by loading data only when required. However, it can cause issues like `LazyInitializationException` if you try to access the data after the session is closed. Eager loading avoids this issue but should be used carefully to prevent unnecessary database load.


## What is N+1 problem and how to solve it ?


The N+1 problem happens when Hibernate executes **one query to fetch the main data, and then additional queries for each related record**, leading to a large number of database calls.

For example, imagine you fetch a list of users. Hibernate runs **1 query** to get all users. Now, if each user has orders (with lazy loading), when you access `user.getOrders()` inside a loop, Hibernate will fire **1 query per user** to fetch orders. So if there are 10 users, you end up with **1 (users) + 10 (orders) = 11 queries**. This becomes a performance issue as data grows because the number of queries increases linearly.

This usually happens due to **lazy loading with collections** when accessing related data in a loop without optimizing the query.

To solve this, the idea is to **fetch related data in a single query instead of multiple queries**. One common way is using **fetch join in HQL**, where you explicitly tell Hibernate to load associations along with the main entity:

```sql
Query query = session.createQuery(
    "SELECT u FROM User u JOIN FETCH u.orders"
);
List<User> users = query.list();
```

**Why not JOINS ?**

Yes, we can use joins, but in Hibernate we specifically use fetch joins. A normal join doesn’t guarantee that related data is fetched, whereas a fetch join ensures everything is loaded in a single query, which helps avoid the N+1 problem.

## Why Lazy loading is default for collections?

Lazy loading is the default for collections in Hibernate mainly because **collections can be large and expensive to load**, and in most cases you don’t always need that data immediately.

If Hibernate made collections eager by default, every time you fetch a parent entity, it would also fetch all related data. For example, if you load a User, it would automatically load all Orders, and each Order might load more related data. This can quickly lead to **huge queries, unnecessary data loading, and performance issues**, especially in real-world systems where relationships are deep.

With lazy loading, Hibernate only fetches the main entity first and delays loading the collection until you actually access it. This helps in **reducing database load, memory usage, and improving performance** because you only fetch what is needed.

Another important reason is to **avoid cascading performance problems** like large joins or even the N+1 issue becoming worse if everything is eagerly loaded without control. Lazy loading gives developers flexibility to decide when to fetch related data using techniques like fetch joins or entity graphs.

In simple terms, lazy loading is the default because it is **safer and more efficient**, and it avoids unnecessary data fetching by loading collections only when required.


## Named queries

Named queries in Hibernate (or JPA) are **predefined queries that you declare once and reuse multiple times** in your application. Instead of writing query strings again and again in different places, you define them at the entity level using annotations, and then just call them by name.

For example, you can define a named query on an entity like this:

```java
@Entity
@NamedQuery(
    name = "User.findByEmail",
    query = "SELECT u FROM User u WHERE u.email = :email"
)
public class User {
    @Id
    private Long id;
    private String email;
}
```

And then use it like this:

```java
Query query = entityManager
    .createNamedQuery("User.findByEmail")
    .setParameter("email", "dev@gmail.com");

User user = (User) query.getSingleResult();
```

The main idea is that the query is **defined once and reused**, which makes the code cleaner and avoids duplication.

One big advantage is that named queries are **validated at application startup**, so if there is any syntax error, you find out early instead of at runtime. They also improve readability and maintainability because all important queries are centralized.

In simple terms, named queries help you **avoid hardcoding queries everywhere**, make your code cleaner, and catch errors early.

## Criteria API basics

The Criteria API in Hibernate (or JPA) is used when you want to **build queries dynamically using Java code instead of writing query strings**. It’s especially useful when query conditions are not fixed and depend on user input, like search filters.

Instead of writing something like HQL as a string, you construct the query step by step using objects. You start with a `CriteriaBuilder`, then create a `CriteriaQuery`, define the root entity, and add conditions programmatically.

A basic example looks like this:

```java
CriteriaBuilder cb = entityManager.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);

Root<User> root = cq.from(User.class);

cq.select(root)
  .where(cb.equal(root.get("name"), "Dev"));

List<User> users = entityManager.createQuery(cq).getResultList();
```

Here, instead of writing `"FROM User WHERE name = 'Dev'"`, you are building the query using Java methods like `cb.equal()`.

The main advantage is that it’s **type-safe and dynamic**, so you can add conditions at runtime without worrying about string errors. It’s commonly used in search APIs where filters like name, age, city, etc., may or may not be present.

In simple terms, Criteria API lets you **build queries using Java code**, making it flexible and safer for dynamic use cases, though it can be slightly more verbose compared to normal HQL.

**How did you handle performance issues in Hibernate?**

When I face performance issues in Hibernate, I usually start by **identifying where the bottleneck is**, instead of jumping directly to fixes.

First, I look at the **SQL queries being generated by Hibernate**. I enable SQL logging (`show_sql` or use logs) and check if there are too many queries being fired for a single request. This helps me quickly identify issues like the **N+1 problem**, where one query loads main data and multiple queries load related data.

If I see too many queries, I check the **fetch strategy**. Many times the issue comes from lazy loading inside loops. To fix this, I use **fetch joins**in HQL or **entity graphs** to load required data in a single query. In some cases, I use **batch fetching** to reduce the number of queries while still keeping lazy loading.

Next, I look at **what data is actually being fetched**. Sometimes we fetch entire entities when we only need a few fields. In such cases, I use **projections or DTO queries** to reduce unnecessary data loading, which improves performance.

I also check for **caching opportunities**. If the same data is being fetched repeatedly, I use Hibernate’s **first-level cache (session-level)** or enable **second-level cache** for frequently accessed data to reduce database hits.

Another area I verify is **transaction boundaries and session usage**. Improper session handling can lead to unnecessary database calls or issues like `LazyInitializationException`. I make sure transactions are properly managed, usually using Spring’s `@Transactional`.

I also review **indexes and database-side performance**, because sometimes the issue is not Hibernate but slow queries at the database level.

## Have you faced LazyInitializationException?

Yes, I’ve faced **LazyInitializationException**, and it’s actually a very common issue when working with Hibernate.

It usually happens when you are using lazy loading and try to access a related entity **after the Hibernate session is closed**. Since lazy-loaded data is fetched only when accessed, Hibernate needs an active session to load it. If the session is already closed, it throws this exception.

For example, you fetch a User inside a service method, the transaction ends, and then in the controller (or outside the transaction) you try to access something like `user.getOrders()`. At that point, Hibernate tries to load orders, but the session is gone → exception occurs.

To fix this, I handle it in a few ways depending on the situation. The most common approach is to **fetch the required data inside the transaction itself**, using things like fetch joins so that everything is loaded before the session closes. Another approach is to use **DTOs**, where I map only the required data inside the service layer and return that instead of entities. This avoids lazy loading issues completely.

In some cases, I also ensure proper use of `@Transactional` so that the session remains active while the data is being accessed. However, I avoid using Open Session in View as a default solution because it can hide performance issues and lead to unintended queries.

In simple terms, the exception happens because **Hibernate tries to lazily load data without an active session**, and the fix is to make sure the required data is fetched within the transaction or avoid lazy loading outside it.

## How do you handle large datasets?

Handling large datasets in Hibernate is mainly about **avoiding loading everything into memory and reducing database load**, because the default behavior can easily cause performance or memory issues.

The first thing I focus on is **pagination**. Instead of fetching all records, I always fetch data in chunks using `setFirstResult()` and `setMaxResults()` so only a limited number of records are loaded at a time.

```sql
Query query = session.createQuery("FROM User");  
query.setFirstResult(0);  
query.setMaxResults(50);  
List<User> users = query.list();
```

This ensures we don’t overload memory when dealing with thousands or millions of records.

Another important approach is **streaming or processing data in batches**. Instead of loading everything into a list, I process records one by one or in chunks, especially for batch jobs. Along with that, I use `flush()` and `clear()` periodically to avoid the Hibernate session cache growing too large.

```sql
for (int i = 0; i < users.size(); i++) {  
    session.save(users.get(i));  
	
    if (i % 50 == 0) {  
        session.flush();  
        session.clear();  
    }  
}
```

I also avoid fetching full entities when not required. Instead, I use **projections or DTO queries** to fetch only the required fields, which reduces memory usage and improves performance.


## Difference between `CrudRepository` and `JpaRepository`

The main difference between `CrudRepository` and `JpaRepository` is about **how much functionality they provide out of the box**.

`CrudRepository` is the most basic interface in Spring Data. It provides only **simple CRUD operations** like save, find by id, delete, and count. It’s minimal and enough if you just need basic database operations.

On the other hand, `JpaRepository` extends `CrudRepository` (and also `PagingAndSortingRepository`), so it includes everything from `CrudRepository` plus additional features. It provides **pagination and sorting support**, batch operations, flushing (`flush()`), and some JPA-specific methods like `saveAndFlush()`. This makes it more powerful and commonly used in real applications.

In simple terms, `CrudRepository` is basic and lightweight, while `JpaRepository` is more feature-rich and convenient for most use cases.


## What is Dirty checking

Dirty checking in Hibernate is a feature where Hibernate **automatically detects changes made to an entity and updates the database without you explicitly calling update()**.

When an entity is in the **persistent state (attached to a session)**, Hibernate keeps track of its original state. If you modify any field of that object, Hibernate compares the current state with the original state when the session is flushed (usually at transaction commit). If it finds any changes, it automatically generates the required SQL update query.

For example:

```java
Session session = sessionFactory.openSession();  
session.beginTransaction();  
  
User user = session.get(User.class, 1); // persistent  
user.setName("New Name"); // no update() call  
  
session.getTransaction().commit(); // Hibernate detects change and updates DB
```

Here, even though we didn’t call `update()`, Hibernate will update the database because it detected that the object was “dirty” (modified).

Dirty checking works only when:

- The entity is in **persistent state**
- There is an active **session/transaction**

If the object is detached, Hibernate won’t track changes automatically.

In simple terms, dirty checking reduces boilerplate code by **automatically syncing object changes with the database**, making development easier and cleaner.

## Cascading (`CascadeType.ALL`, etc.)

**Cascade types in Hibernate define how operations performed on a parent entity should be automatically applied to its related child entities**. Instead of manually saving or deleting child objects, you can configure cascading so that Hibernate handles it for you.

For example, if you have a `User` and it has a list of `Orders`, when you save the user, you may also want all orders to be saved automatically. That’s where cascading comes in.

Hibernate provides different cascade types, each controlling a specific operation. 
- `PERSIST` means when you save the parent, the child entities are also saved. 
- `MERGE` ensures that when you update or merge the parent, the changes are also applied to the children. 
- `REMOVE`means deleting the parent will also delete all related child entities. 
- `REFRESH` reloads both parent and child from the database, and `DETACH`removes both from the session.
-  `ALL` which is a combination of all cascade types, meaning every operation on the parent will be applied to the children.

For example:

```java
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL)  
private List<Order> orders;
```

Here, any operation like save, update, or delete on `User` will automatically apply to its `orders`.

In simple terms, cascading helps you **avoid writing repetitive code for child entities** and keeps parent-child operations consistent. However, it should be used carefully, especially with `REMOVE`, because deleting a parent can unintentionally delete a lot of related data.**


## Optimistic vs pessimistic locking

Optimistic and pessimistic locking are ways to **handle concurrent access to data**, so that multiple users don’t corrupt data when updating the same record.

In **optimistic locking**, the idea is ==“*conflicts are rare, so don’t lock anything upfront*”==. Instead, Hibernate allows multiple users to read and even modify the same data, but before updating, it checks whether the data was changed by someone else. This is usually done using a version field (like `@Version`). If the version has changed, Hibernate throws an exception, and you handle it (retry or show error). This approach improves performance because there are no locks, but you need to handle conflicts when they happen.

In **pessimistic locking**, the idea is ==“*conflicts might happen, so prevent them upfront*”==. Here, when a user reads data for update, Hibernate places a database lock on that row. Other users cannot modify (or sometimes even read) that data until the lock is released. This ensures data consistency but can reduce performance and cause blocking if many users are trying to access the same data.

In simple terms, optimistic locking is **non-blocking and checks conflicts later**, while pessimistic locking is **blocking and prevents conflicts early**.

## What is difference between `get()` and `load()` ?

In Hibernate, load() and get() are both used to fetch an entity by its primary key, but they behave quite differently under the hood.

- The `get()` method immediately hits the database and returns the actual entity object; if no record is found, it simply returns null. Because of this behavior, `get()` is considered safe and is typically used when we are unsure whether the data exists and we need the complete object right away.
- On the other hand, the `load()` method follows a lazy loading approach. It does not query the database immediately; instead, it returns a proxy object (a placeholder). The actual database call happens only when we try to access a property of that object. If the record does not exist, `load()` throws an `ObjectNotFoundException`, but only at the time of accessing the data, not when the method is called. This makes `load()` more efficient in scenarios where we only need a reference to the entity, such as setting a foreign key relationship, without actually needing the full data.