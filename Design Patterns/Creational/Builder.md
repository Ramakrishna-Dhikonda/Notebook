# Introduction to Builder design pattern

The **Builder pattern** is a Creational design pattern used to construct complex objects step by step, especially when an object has many fields or optional parameters. Instead of passing everything in a constructor, you build the object step by step using setter-like methods. The setter methods in the Builder class return the Builder instance itself, allowing method chaining to set optional values in a clean and readable way.

**In simple words** 
The Builder pattern is basically used when you have an object with a lot of fields, especially optional ones, and you don’t want to deal with big messy constructors. Instead of passing everything at once, you create the object step by step.

You use a Builder class where you set values using methods, and each method returns the builder itself, so you can chain them like `.name().age().city()`. Finally, you call `build()` to get the actual object.

It mainly solves the problem of constructors becoming hard to read and maintain when there are too many parameters, and it makes the code much cleaner and easier to understand.

**Example :**

```Java
public class Computer {  
    private String brand;  
    private String model;  
    private Integer price;  
	
    public Computer(ComputerBuilder builder) {  
        this.brand = builder.brand;  
        this.model = builder.model;  
        this.price = builder.price;  
    }  
	
    //Getters... (Setter aren't rquired - should be a read-only upon creation)
	
    static class ComputerBuilder {  
	    //Required parameter
        private final String brand;  
        //Optional parameters  
        private String model;  
        private Integer price;  
		
        public ComputerBuilder(String brand) {  
            this.brand = brand;  
        }  
		
        public ComputerBuilder setModel(String model) {  
            this.model = model;  
            return this;  
        }  
		
        public ComputerBuilder setPrice(Integer price) {  
            this.price = price;  
            return this;  
        }  
		
        public Computer build() {  
            return new Computer(this);  
        }  
    }  
}
```
