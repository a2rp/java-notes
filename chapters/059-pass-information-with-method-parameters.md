# 059 - Pass Information with Method Parameters

**Course section:** Methods and scope  
**Prerequisites:** Chapter 058 - Solve Tasks by Planning Methods  
**Core idea:** Organize reusable Java tasks and pass information into them clearly.

| [Previous: Solve Tasks by Planning Methods](058-solve-tasks-by-planning-methods.md) | [All chapters](../README.md) | [Next: Return Results from Methods](060-return-results-from-methods.md) |
| --- | :---: | ---: |

## 1. Declare parameters

Parameters are named variables listed in a method declaration. They let a method receive information from its caller.

```java
static void greet(String name) {
    System.out.println("Hello, " + name);
}
```

Here, `name` is a parameter of type `String`.

## 2. Pass arguments when calling

An argument is the value supplied in a method call. Its type and position must match the parameter list.

```java
greet("Nia");
greet("Omar");
```

The first call passes `"Nia"` into the `name` parameter.

## 3. Use multiple parameters

Separate parameters with commas. Each argument is matched by position.

```java
static void printOrder(String item, int quantity) {
    System.out.println(quantity + " x " + item);
}

printOrder("Notebook", 3);
```

The order and types matter. This method expects a String first and an int second.

## 4. Java passes arguments by value

Java passes a copy of each argument value to the method. For a primitive, the copied value is the number or boolean. For an object reference, the copied value is the reference, so the method can mutate the referenced object but reassigning its parameter does not change the caller's variable.

### Solved review questions

1. What is a parameter? **Answer:** A named input variable in a method declaration.
2. What is an argument? **Answer:** A value passed at a method call.
3. How are multiple parameters separated? **Answer:** With commas.

### Solved exercises

1. Declare a method that accepts an int named `count`. **Solution:** `static void printCount(int count)`.
2. Call a method with a String and a double. **Solution:** Pass the String argument first and double second if that is the declared order.
3. What does a method expecting `(String, int)` accept? **Answer:** A String first, then an int.

### Solved coding challenge

Write a method that prints a named product and its unit price, then call it for two products.

```java
class ProductLabels {
    static void printProduct(String name, double price) {
        System.out.println(name + ": $" + price);
    }

    public static void main(String[] args) {
        printProduct("Pencil", 0.75);
        printProduct("Notebook", 2.50);
    }
}
```

| [Previous: Solve Tasks by Planning Methods](058-solve-tasks-by-planning-methods.md) | [All chapters](../README.md) | [Next: Return Results from Methods](060-return-results-from-methods.md) |
| --- | :---: | ---: |
## References

- [Method parameters](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
