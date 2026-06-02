# Introduction

**Object-Oriented-Programming** is a programming approach where everything is treated as **Objects** which consists of **State** in the form of attributes, and **Behaviour** in the form of methods. The key concepts of OOP includes: 

1. Class
2. Object
3. Inheritance
4. Encapsulation
5. Polymorphism
6. Abstraction

## Class

Class is not a real-world entity. It is just a template or blueprint or prototype from which objects are created. A Class is a group of variables of different data types and a group of methods. We can also say that a Class is a user-defined data type. Also, it does not occupy any memory.

It is composed of name, attributes, and methods. Access Modifiers ( `public` , `private` , `default` , `protected` ) are used for having limited or public access to that class so that it can be used by other programs in Java.


## Object

An object is an instance of a Java class, which has its own identity, behavior, and state. Basically, an object is created using the new keyword and the state of an object is stored in a variable, whereas the behavior of an object is displayed using functions (methods).
## Inheritance

**Inheritance** is a fundamental concept of Object-Oriented Programming (OOP) using which a Java class can inherit the State and Behaviour (*Fields and Methods*) of another Java class. It helps in reusing code from related classes, thereby reducing the need to write a lot of boilerplate code. The class that is inherited is called the **parent (or superclass)**, and the class that inherits is called the **child (or subclass)**. Inheritance is achieved using the `extends`  keyword.

_Java does not support multiple inheritance because it can lead to ambiguity and complexity, especially the diamond problem._

The diamond problem occurs when a class inherits from two classes that have a common ancestor. This can lead to conflicts in the inheritance of methods. For example, if a class inherits from two classes that both have a method called `foo()`, it is not clear which method should be called when the `foo()` method is invoked on an instance of the class.

Prefer composition instead of inheritance whenever possible.  

Inheritance tightly connects child classes to parent classes, so even a small change in the parent can unexpectedly break subclasses.

Use inheritance only when there is a true “is-a” relationship.  

For example, a `Dog` is an `Animal`, so inheritance makes sense there. If you find yourself overriding many methods from the parent class, it usually means inheritance is the wrong choice and composition would be better.

Also, always use `@Override` when overriding methods. It helps the compiler catch mistakes like wrong method names or incorrect parameters.
## Encapsulation

*Encapsulation is a way of saying "Don't touch my internals"*

Encapsulation is the process of bundling data and the methods that operate on it as a single unit, while hiding internal state from outside world.

```Java
public class BankAccount {
    private double balance;  // hidden — no direct access
    private List<String> transactionLog = new ArrayList<>();

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        balance += amount;
        transactionLog.add("Deposited: " + amount);
    }

    public double getBalance() { return balance; }  // controlled read
    // No setter for balance — intentional
}
```

Encapsulation is not just making variables `private` and using getters/setters.  
Real encapsulation means the class itself controls and protects its own data rules.

For example, if you give a method like `setBalance(double)`, anyone can set any balance value directly, which can break the rules of the class.

Also, if a getter returns a modifiable list, other code can change your internal data from outside the class.

Instead of returning the actual list, return a read-only version using `Collections.unmodifiableList(transactionLog)`.


**Observation** 

The outside world can **read** the balance here, but it still cannot modify it directly. That’s the important difference.

This is allowed:

```java
double b = account.getBalance();
System.out.println(b);
```

But this is NOT allowed:

```java
account.balance = 100000;
```

because `balance` is `private`. The only way to change the balance is through methods like:

```java
deposit()
withdraw()
```

and those methods enforce rules (invariants), such as:

```java
if(amount <= 0)
```

So encapsulation is not about “nobody can see the data.”  
It’s about:

- controlling how data changes
- protecting business rules
- preventing invalid state

Now compare this bad version:

```java
public void setBalance(double balance) {
    this.balance = balance;
}
```

Now anyone can do:

```java
account.setBalance(-999999);
```

which breaks the rules of a real bank account.

So the difference is:

- `getBalance()` → safe controlled read
- `setBalance()` → dangerous unrestricted write

A class should expose behavior (`deposit`, `withdraw`) instead of exposing unrestricted state modification.
## Polymorphism

The process of achieving one thing in different forms is known as Polymorphism. In Java we can achieve polymorphism in two ways:

1. Overloading (Compile time polymorphism)
2. Overriding (Runtime polymorphism)
### Overloading

This polymorphism is also known as static polymorphism. This type of polymorphism can be achieved by overloading the functions of a class. When there are multiple functions with the same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by changes in the number of arguments or/and a change in the type of arguments.

### Overriding

It is also known as Dynamic Method Dispatch. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding. Method overriding, on the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.


## Abstraction

Abstraction is the process of hiding implementation details and showing only functionality to the user. Abstraction lets you focus on, what an object does, instead of how it does. We can achieve abstraction in java in two ways. By using Abstract classes and by using Interfaces. We can achieve 100% abstraction by using interfaces.

Use an interface when you want to define a contract or capability that can be implemented by unrelated classes. 
Use an abstract class when you want to provide a common base class with shared state and behavior. 

If the relationship is "can do", prefer an interface. 
If the relationship is "is a", prefer an abstract class. 

In modern Java, interfaces are generally preferred unless shared state, constructors, or substantial common implementation are required.