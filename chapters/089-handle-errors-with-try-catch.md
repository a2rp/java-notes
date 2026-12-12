# 089 - Handle Exceptions with try-catch

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 088-debug-programs-systematically - Debug Programs Systematically

**Core idea:** Use try-catch when a specific operation can fail and your program has a useful recovery or message to provide.

| [Previous: Debug Programs Systematically](088-debug-programs-systematically.md) | [All chapters](../README.md) | [Next: Solve Programming Problems Step by Step](092-solve-programming-problems-step-by-step.md) |
| --- | :---: | ---: |

## The try and catch blocks

Place statements that may throw an exception inside `try`. A matching `catch` receives the exception and handles it. If no exception occurs, the catch block is skipped.

```java
try {
    int value = Integer.parseInt("42");
    System.out.println(value);
} catch (NumberFormatException exception) {
    System.out.println("Enter a whole number.");
}
```

## Choose a meaningful exception type

Catch the narrowest type your code can handle. `NumberFormatException` is appropriate for invalid numeric text. An `IOException` may be handled around file access. Catching `Exception` can hide unrelated programming mistakes, so use it only at a boundary where a broad fallback is intentional.

Checked exceptions must be caught or declared with `throws`. Unchecked exceptions, such as `IllegalArgumentException`, do not require that declaration.

## Use finally for cleanup logic

A `finally` block runs after the try/catch flow whether an exception occurred or not, and is often used for cleanup in older code. For closeable resources, prefer try-with-resources, covered in a later chapter. Do not use an empty catch block because it silently discards the failure.

## Solved review questions

1. **Does the catch block run when the try block succeeds?**

   No. It runs only when a matching exception is thrown.

2. **Which is a better catch for parsing an integer: Exception or NumberFormatException?**

   NumberFormatException, because it describes the failure that can be handled.

3. **What does finally help with?**

   Code that should run after the try/catch flow, commonly cleanup when try-with-resources is not used.

## Solved exercises

1. **Complete a handler for invalid integer input text.**

   Use `catch (NumberFormatException exception)` and show a clear message asking for a whole number.

2. **Why is `catch (Exception e) {}` risky?**

   It hides failures without taking useful action, making debugging and recovery harder.

3. **Does finally replace a catch block?**

   No. finally is for follow-up/cleanup behavior; catch handles a matching exception.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class ParseInput {
    static int parseAge(String text) {
        try {
            int age = Integer.parseInt(text);
            if (age < 0) {
                throw new IllegalArgumentException("age cannot be negative");
            }
            return age;
        } catch (NumberFormatException exception) {
            System.out.println("Please enter age as a whole number.");
            return -1;
        }
    }

    public static void main(String[] args) {
        System.out.println(parseAge("28"));
        System.out.println(parseAge("twenty"));
    }
}
```

| [Previous: Debug Programs Systematically](088-debug-programs-systematically.md) | [All chapters](../README.md) | [Next: Solve Programming Problems Step by Step](092-solve-programming-problems-step-by-step.md) |
| --- | :---: | ---: |
## References

- [The try statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
