Let’s look at the main components and concepts that make Hibernate work.

1. **Configuration**
2. **SessionFactory**
3. **Session**
4. **Transaction**
5. **Query**
6. **Criteria**

### Configuration

The Hibernate configuration is essential for setting up the framework and establishing the connection between the Java application and the database, so that it knows **how to connect to the database** and **how to map Java classes to database tables**.

In simple words, it tells Hibernate: **Which database to use ?  How to connect to it ?  Which Java classes are entities ?  What Hibernate settings should be applied ?**

There are two common ways to configure Hibernate:

**XML Based Configuration**

In the XML-based approach, all database connection details, Hibernate properties, and entity mappings are defined in a file called `hibernate.cfg.xml`. When the application starts, Hibernate reads this XML file using the `Configuration` class, loads the settings, registers the mapped entity classes, and creates a `SessionFactory`. From this `SessionFactory`, Hibernate opens `Session` objects that are used to perform database operations.

**Java Based Configuration**

In the Java-based configuration approach, the same information is provided directly through Java code using properties and annotations. Entity classes are annotated with annotations such as `@Entity` and `@Table` to define table mappings, while database and Hibernate settings are set programmatically using the `Configuration` class. 

Although the way configuration is defined is different, internally Hibernate follows the same flow in both approaches—reading the configuration, building the `SessionFactory`, creating sessions, and interacting with the database. In simple terms, XML configuration stores settings in an external file, while Java configuration defines them in code, but both achieve the same goal of enabling Hibernate to manage database interactions using Java objects.

### Session Factory

The SessionFactory is an interface in hibernate that is responsible for creating and managing session instances. It is created during the application’s start up based on the configuration settings by the configuration object. SessionFactory is a heavy weight object and typically only one instance will be created in a application but if your application needs to interact with multiple databases, each with its own configuration, you may consider having a separate SessionFactory for each database. This allows you to manage the connections, configurations, and transactions independently for each database.

Creating a SessionFactory is a resource-intensive operation. It involves parsing configuration files, setting up connection pools, and other initialization steps. Frequent creation of new SessionFactory instances can lead to unnecessary resource consumption, such as increased memory usage and CPU cycles.

SessionFactory holds second-level cache (optional) of data.


### Session

Session object holds first level of cache (mandatory).

In Hibernate, Session is an interface between the data stored in the database and the application. It acts as a bridge between your Java application and Hibernate's ORM (Object-Relational Mapping) capabilities.
- The primary purpose of a Session is to perform CRUD (Create, Read, Update, Delete) operations on persistent objects. It allows you to save, delete, and update instances of persistent classes. 
- Session objects are used to manage transactions. They provide methods to begin, commit, and roll back transactions, making it easier to ensure data consistency.
- Sessions include a first-level cache (session cache) for storing objects that have been loaded or created during the session's lifecycle. This cache helps improve performance by reducing the number of database calls.
- It allows you to create and execute HQL (Hibernate Query Language) or Criteria queries, facilitating complex data retrieval operations.

### Transaction

In simpler terms, the transaction management feature helps you ensure that when you're making changes to your database, either all those changes are saved successfully, or none of them are. This prevents situations where only some changes are saved, leaving your data in an inconsistent state.

Imagine you're transferring money between two bank accounts. With transaction management, if something goes wrong during the transfer, like an error or a system crash, the entire transaction is rolled back, so neither account ends up with the wrong balance.

Hibernate provides a `Transaction` interface for managing transactions. However, you typically won't use it directly. Instead, you'll leverage either:

- **Programmatic Transaction Management:** You manually begin, commit, and rollback transactions using the `Session` object's `beginTransaction()`, `commit()`, and `rollback()` methods.
- **Declarative Transaction Management (Spring only):** Spring's `@Transactional` annotation offers a concise way to declare transactional behaviour on methods or classes.

### Query & Criteria

Hibernate provides **Query and Criteria components** to fetch data from the database in an object-oriented way instead of writing raw SQL.

- Hibernate Query is used to write HQL queries instead of raw SQL. HQL works with entities instead of tables. 
- Criteria is used to build queries programmatically using Java code, which is useful for dynamic conditions. Query is simpler, while Criteria is more flexible

**Query Example** The Query component is used when you want to **write queries similar to SQL but in Hibernate style (HQL/JPQL)**.
```Java
Query query = session.createQuery("FROM User WHERE age > :age");
query.setParameter("age", 25);

List<User> users = query.list();
```

**Criteria Example** Criteria is used when you want to **build queries dynamically using Java code instead of strings**.
```Java
CriteriaBuilder cb = session.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);
Root<User> root = cq.from(User.class);

cq.select(root)
  .where(cb.greaterThan(root.get("age"), 25));

List<User> users = session.createQuery(cq).getResultList();
```

