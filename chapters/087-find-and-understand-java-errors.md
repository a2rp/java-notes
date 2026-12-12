# 087 - Find and Understand Java Errors

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 086-work-with-java-dates-and-times - Work with Java Dates and Times

**Core idea:** Classify a problem as a compile-time error, a runtime failure, or incorrect logic so you can choose the right fix.

| [Previous: Work with Java Dates and Times](086-work-with-java-dates-and-times.md) | [All chapters](../README.md) | [Next: Handle Different Exceptions](090-handle-different-exceptions.md) |
| --- | :---: | ---: |

## Three kinds of problems

A compile-time error prevents Java from building the program. Examples include a missing semicolon, an unknown variable, or passing a String where an int is required. The compiler reports a location and a message.

A runtime exception happens while a compiled program runs. Dividing an integer by zero throws ArithmeticException. Reading index 4 from an array of length 3 throws ArrayIndexOutOfBoundsException.

A logical error lets the program run but produces a wrong result. For example, `price - taxRate` is valid Java but is probably not the intended tax calculation.

## Read the message and locate the cause

Start with the first useful compiler diagnostic or the exception type and message. Read the source line it identifies, then inspect nearby values and the operation being performed. A stack trace lists the call path; the first line that points into your own code is often the best starting point.

Example: `Exception in thread "main" java.lang.ArithmeticException: / by zero` tells you the operation failed at runtime because the divisor was zero. The stack trace then identifies the line.

## Fix the cause, not just the symptom

Check assumptions before adding a catch block. If a divisor must be positive, validate it before dividing. If a variable has the wrong type, correct the type or conversion. A catch that hides the exception can make a wrong result look successful.

```java
int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw new IllegalArgumentException("denominator must not be zero");
    }
    return numerator / denominator;
}
```

## Solved review questions

1. **What kind of problem is a misspelled variable name?**

   A compile-time error, because the compiler cannot resolve the name.

2. **The program runs but calculates a discount by adding it. What kind of problem is this?**

   A logical error. The code is valid but its result is wrong.

3. **Should every problem be fixed by catching Exception?**

   No. Find and correct the cause. Catch only failures the program can handle meaningfully.

## Solved exercises

1. **Classify `int total = "12";`.**

   Compile-time error: String cannot be assigned to int without parsing.

2. **Classify `int result = 8 / 0;`.**

   Runtime exception: integer division by zero throws ArithmeticException.

3. **Suggest a safe response when a user enters a negative quantity.**

   Validate the quantity and report that it must be zero or greater before calculating.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class ErrorCategories {
    static int safeDivide(int numerator, int denominator) {
        if (denominator == 0) {
            throw new IllegalArgumentException("denominator must not be zero");
        }
        return numerator / denominator;
    }

    public static void main(String[] args) {
        System.out.println(safeDivide(20, 4));
        try {
            safeDivide(20, 0);
        } catch (IllegalArgumentException exception) {
            System.out.println("Input problem: " + exception.getMessage());
        }
    }
}
```

| [Previous: Work with Java Dates and Times](086-work-with-java-dates-and-times.md) | [All chapters](../README.md) | [Next: Handle Different Exceptions](090-handle-different-exceptions.md) |
| --- | :---: | ---: |
## References

- [Exceptions](https://dev.java/learn/exceptions/)
