# 127 - Write Short Behaviors with Lambdas

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 126-run-work-with-java-threads - Run Work with Java Threads

**Core idea:** Use lambda expressions to provide concise implementations of functional interfaces.

| [Previous: Run Work with Java Threads](126-run-work-with-java-threads.md) | [All chapters](../README.md) | [Next: Handle Optional Values Clearly](128-handle-optional-values-clearly.md) |
| --- | :---: | ---: |

## Functional interfaces

A functional interface has one abstract method. Java can represent its implementation with a lambda. For example, `Runnable` has `run`, and `Predicate<T>` tests a value and returns a boolean.

```java
Predicate<String> hasText = text -> !text.isBlank();
```

## Lambda syntax

A lambda uses parameters, an arrow, and a body. Types can often be inferred from the target interface. A single expression can omit braces and `return`; a block body with multiple statements needs braces and an explicit return where a value is required.

## Capture only effectively final locals

A lambda can use local variables that are final or effectively final, meaning they are assigned once and not changed afterward. This keeps captured values predictable.

Use lambdas for short behavior passed to methods such as `forEach`, `removeIf`, `sort`, and stream operations. For complex logic, a named method can be clearer.

## Solved review questions

1. **How many abstract methods does a functional interface have?**

   One.

2. **What does the arrow separate in a lambda?**

   Parameters from the lambda body.

3. **Can a lambda freely change a captured local variable?**

   No. Captured local variables must be final or effectively final.

## Solved exercises

1. **Write a lambda that tests whether a number is positive.**

   `number -> number > 0`.

2. **What interface can represent a function from String to Integer?**

   `Function<String, Integer>`.

3. **When is a method reference useful?**

   When an existing method already matches the needed functional-interface signature.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Predicate;

class LambdaFilter {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Asha", "", "Milan", "Ravi"));
        Predicate<String> hasText = name -> !name.isBlank();
        names.removeIf(hasText.negate());
        names.sort((left, right) -> left.compareToIgnoreCase(right));
        names.forEach(name -> System.out.println(name));
    }
}
```

| [Previous: Run Work with Java Threads](126-run-work-with-java-threads.md) | [All chapters](../README.md) | [Next: Handle Optional Values Clearly](128-handle-optional-values-clearly.md) |
| --- | :---: | ---: |
## References

- [Lambda expressions](https://dev.java/learn/lambdas/)
