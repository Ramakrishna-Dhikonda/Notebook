# Introduction

The Abstract Factory pattern is used when you want to create **families of related objects** without exposing the exact class that gets created. Instead of directly creating objects using `new`, you delegate the creation to a factory.

Let’s take a **database example**.

You have a common interface called `Connection`. Now different databases like Oracle and MySQL will implement this interface. So you’ll have something like `OracleConnection` and `MySQLConnection`.

Now instead of creating these directly in your code, you introduce a **factory layer**.

You create a factory interface, say `DatabaseFactory`, which has a method like `getConnection()`. Then you create concrete factories like `OracleFactory` and `MySQLFactory`. Each factory knows how to create its own connection object.

So:
- `OracleFactory` returns `OracleConnection`
- `MySQLFactory` returns `MySQLConnection`

Now in your application code, you don’t care which database you are using. You just ask the factory for a connection. Based on configuration (like DB type), the correct factory is used, and it gives you the appropriate connection object.

The key idea is:
- You are not directly creating objects
- You are delegating object creation to factories
- And the client code works only with interfaces, not implementations

This makes the system flexible. If tomorrow you add another database like PostgreSQL, you just add a new factory and implementation without changing existing code.

In simple terms, Abstract Factory helps you switch between related implementations (like different databases) cleanly without touching the core logic.


## Example

**Common Interfaces**

```Java
public interface Connection {
    void connect();
}
```

```Java
public interface QueryExecutor {
    void executeQuery(String query);
}
```

**My SQL Implementation**

```Java
public class MySQLConnection implements Connection {
    public void connect() {
        System.out.println("Connecting to MySQL database");
    }
}
```

```Java
public class MySQLQueryExecutor implements QueryExecutor {
    public void executeQuery(String query) {
        System.out.println("Executing MySQL query: " + query);
    }
}
```

**Oracle SQL Implementation**

```Java
public class OracleConnection implements Connection {
    public void connect() {
        System.out.println("Connecting to Oracle database");
    }
}
```

```Java
public class OracleQueryExecutor implements QueryExecutor {
    public void executeQuery(String query) {
        System.out.println("Executing Oracle query: " + query);
    }
}
```

**Abstract Factory**

```Java
public interface DatabaseFactory {
    Connection getConnection();
    QueryExecutor getQueryExecutor();
}
```

**Concrete Factories**

```Java
public class MySQLFactory implements DatabaseFactory {
    public Connection getConnection() {
        return new MySQLConnection();
    }
    
    public QueryExecutor getQueryExecutor() {
        return new MySQLQueryExecutor();
    }
}
```

```Java
public class OracleFactory implements DatabaseFactory {
    public Connection getConnection() {
        return new OracleConnection();
    }
	
    public QueryExecutor getQueryExecutor() {
        return new OracleQueryExecutor();
    }
}
```

**Usage**

```Java
public class DatabaseService {
	private final DatabaseFactory databaseFactory;
	public DatabaseService(DatabaseFactory factory) {
		this.databaseFactory = factory;
	}
	
    public void fetchUsers() {
		Connection connection = databaseFactory.getConnection();
        QueryExecutor executor = databaseFactory.getQueryExecutor();
		
        connection.connect();
        executor.executeQuery("SELECT * FROM users");
    }
}
```