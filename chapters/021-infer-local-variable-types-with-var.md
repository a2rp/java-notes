# 021 - Infer Local Variable Types with var

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 020 - Understand Reference Types  
**Core idea:** Learn the Java type concept through small, practical examples.

| [Previous: Understand Reference Types](020-understand-reference-types.md) | [All chapters](../README.md) | [Next: Convert Values with Type Casting](022-convert-values-with-type-casting.md) |
| --- | :---: | ---: |

## 1. Let Java infer a local type

Since Java 10, `var` lets the compiler infer the type of a local variable from its initializer.

```java
var learnerName = "Riley"; // String
var lessonCount = 12;      // int
var progress = 0.75;       // double
System.out.println(learnerName + " has " + lessonCount + " lessons.");
```

This is still statically typed Java. After inference, each variable has a specific type.

## 2. An initializer is required

The compiler needs an expression from which to infer a type. A bare declaration cannot use `var`.

```java
var city = "Pune";
// var value; // Does not compile: no initializer for inference
```

The inferred type does not change when the variable is reassigned.

```java
var count = 3; // int
count = 4;
// count = 4.5; // Does not compile: count remains int
```

## 3. var has limited locations

Use `var` for local variables with an initializer. It cannot declare a field, method parameter, or method return type. Array initializers need an explicit array type when using `var`.

```java
var names = new String[] {"Ava", "Noah"};
```

## 4. Use it when the type is clear

Type inference can reduce repetition when the initializer makes the type obvious. An explicit type may be more readable when the inferred type is not immediately clear.

```java
var message = "Ready"; // clearly String
String message2 = "Also ready"; // explicit type is equally clear
```

### Solved review questions

1. Which Java version introduced local variable `var`? **Answer:** Java 10.
2. Does `var` make Java dynamically typed? **Answer:** No. The compiler infers a fixed type.
3. Can a method parameter be declared with `var`? **Answer:** No.

### Solved exercises

1. Infer an integer variable from 25. **Solution:** `var attempts = 25;`
2. Infer a string variable from a text literal. **Solution:** `var course = "Java";`
3. Declare a `var` array of booleans. **Solution:** `var answers = new boolean[] {true, false};`

### Solved coding challenge

Use `var` for local values whose types are obvious, then print a short order summary.

```java
class OrderSummary {
    public static void main(String[] args) {
        var itemName = "Notebook";
        var quantity = 3;
        var unitPrice = 2.50;
        var total = quantity * unitPrice;

        System.out.println(itemName + " x " + quantity);
        System.out.println("Total: $" + total);
    }
}
```

| [Previous: Understand Reference Types](020-understand-reference-types.md) | [All chapters](../README.md) | [Next: Convert Values with Type Casting](022-convert-values-with-type-casting.md) |
| --- | :---: | ---: |
## References

- [The var type identifier](https://dev.java/learn/language-basics/)
