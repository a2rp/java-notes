# 090 - Handle Different Exceptions

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 089-handle-errors-with-try-catch - Handle Exceptions with try-catch

**Core idea:** Use separate catch blocks for different failures, and order related exception types from most specific to most general.

| [Previous: Handle Exceptions with try-catch](089-handle-errors-with-try-catch.md) | [All chapters](../README.md) | [Next: Design Clear Program Logic](093-design-clear-program-logic.md) |
| --- | :---: | ---: |

## Multiple catch blocks

One try block can be followed by several catch blocks. Java checks them in order and runs the first compatible handler. This lets a program respond differently to invalid text and missing files.

```java
try {
    int count = Integer.parseInt(input);
    System.out.println(100 / count);
} catch (NumberFormatException exception) {
    System.out.println("Enter a whole number.");
} catch (ArithmeticException exception) {
    System.out.println("The number must not be zero.");
}
```

## Catch order matters

A catch for a subclass must appear before a catch for its superclass. For example, `FileNotFoundException` must come before `IOException`; otherwise the broader handler would already catch it and the narrower one is unreachable.

Avoid broad handlers unless they are an intentional final fallback. Preserve useful context when reporting the failure.

## Multi-catch for one response

Use `catch (TypeA | TypeB exception)` when unrelated exceptions share the same handling. The alternatives cannot be in a subclass relationship. For example, `IOException | SQLException` can be grouped, while `FileNotFoundException | IOException` cannot.

The multi-catch variable is effectively final, so do not reassign it.

## Solved review questions

1. **Which catch comes first: IOException or FileNotFoundException?**

   FileNotFoundException first because it is a subclass of IOException.

2. **Can a multi-catch combine NumberFormatException and IOException?**

   Yes. They are unrelated exception types.

3. **Can a multi-catch combine IOException and FileNotFoundException?**

   No. One alternative is a subtype of the other.

## Solved exercises

1. **Why can a general Exception catch make later catches invalid?**

   It already catches those exception subclasses, making later handlers unreachable.

2. **Choose a catch for a malformed integer string.**

   NumberFormatException.

3. **When is multi-catch useful?**

   When distinct exception types need the same recovery behavior.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.IOException;

class MultipleHandlers {
    static void process(String text) {
        try {
            int amount = Integer.parseInt(text);
            if (amount == 0) {
                throw new IOException("amount must not be zero");
            }
            System.out.println(100 / amount);
        } catch (NumberFormatException exception) {
            System.out.println("Invalid number: " + text);
        } catch (IOException exception) {
            System.out.println("Input problem: " + exception.getMessage());
        }
    }

    public static void main(String[] args) {
        process("5");
        process("zero");
        process("0");
    }
}
```

| [Previous: Handle Exceptions with try-catch](089-handle-errors-with-try-catch.md) | [All chapters](../README.md) | [Next: Design Clear Program Logic](093-design-clear-program-logic.md) |
| --- | :---: | ---: |
## References

- [Exceptions tutorial](https://dev.java/learn/exceptions/)
