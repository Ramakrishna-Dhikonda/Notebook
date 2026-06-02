# Introduction to Hibernate

Before talking about Hibernate, we need first to understand the **JPA**. **JPA** or **Java Persistence API** is a standard for mapping Java objects to relational databases, where each Java class is represented as a table in the database (and multiple instances of a object represents multiple rows of the table)

Whereas we have some problems here because **JPA** is just a specification, meaning it only provides interfaces to interact with databases and does not have any implementation. We can add all the **JPA annotations** in our code to integrate with the database, but without an implementation, nothing will actually happen. Therefore, to work with JPA, we need an implementation, and **Hibernate** provides that implementation.

**What is Hibernate ?**

**Hibernate** is an open-source ORM (Object-Relational Mapping) framework used to integrate Java applications with relational databases. In Hibernate, each Java class (entity) is represented as a table in the database, and multiple instances of a class represent multiple rows in that table. Compared to traditional frameworks such as JDBC, Hibernate provides several advanced features, including DDL operations, HQL Queries, Automatic key generation, cache support, and lazy initialization. 

**Features of Hibernate**

1. **Auto DDL :** Hibernate framework support Auto DDL operations. In JDBC manually we have to create table and declare the datatype for each and every column. But hibernate can do DDL operations for you internally like creation of table, drop a table, alter a table etc.
2. **HQL Language :** Hibernate internally uses HQL (Hibernate Query Language) which is object-oriented version of SQL. It generates the database independent queries. So, you don't need to write database specific queries. Before Hibernate, if database is changed for the project, we need to change the SQL query as well that leads to the maintenance problem.
3. **Auto Primary Key Generation :** Hibernate supports Auto Primary key generation. It means in JDBC we have to manually set a primary key for a table. But hibernate can this task for you.
4. **Cache Support :** Hibernate supports Cache Memory whereas JDBC does not support cache memory.
5. **Lazy Initialization :** Hibernate support lazy initialization using proxy objects.


## Hibernate Life Cycle

The Hibernate life cycle consists of four main states: 
- **Transient**
- **Persistent**
- **Detached**
- **Removed**

Each of these states represents a specific state of an object in the Hibernate framework.

**Transient State -** When an object is created using the "`new`" keyword, it is in the transient state. The object is not associated with any Hibernate session, and no database operations are performed on it. The object is simply a Plain Old Java Object (POJO) that is not yet persisted in the database.

```Java
// Creating a new object in the transient state
Employee employee = new Employee();
employee.setName(“John”);
employee.setAge(30);
```

**Persistence State -** When an object is associated with a Hibernate session, it enters the persistent state. In this state, the object is associated with a specific Hibernate session and is actively managed by Hibernate. Any changes made to the object will be tracked by Hibernate and will be persisted to the database when the session is flushed.

```Java
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

Student s = new Student();
s.setName("Dev");

session.save(s);  // Now s is in Persistent state
tx.commit();
```

OR when fetching from DB:

```Java
Student s = session.get(Student.class, 1); // Persistent
```

**Detached State -** When a persistent object is no longer associated with a Hibernate session, it enters the detached state. This means that the object is no longer actively managed by Hibernate, and any changes made to it will not be persisted to the database. However, the object is still a valid Java object and can be re-associated with a Hibernate session in the future.

```Java
//Loading an existing object into a Hibernate session
Session session = HibernateUtil.getSessionFactory().openSession();
Employee employee = session.get(Employee.class, 1L);

//Detaching the object from the Hibernate session
session.evict(employee);

//Modifying the object in the detached state
employee.setAge(35);

//Re-associating the object with a Hibernate session
session.beginTransaction();
session.update(employee);
```


**Removed State -** When an object is deleted from the database, it enters the removed state. This means that the object is no longer associated with the database, and any attempts to modify it or re-associate it with a Hibernate session will result in an exception.

```Java
// Loading an existing object into a Hibernate session
Session session = HibernateUtil.getSessionFactory().openSession();  
Employee employee = session.get(Employee.class, 1L);  
  
// Deleting the object from the database and entering the Removed state  
session.beginTransaction();  
session.delete(employee);
```
