# 133 - Throw and Declare Java Exceptions

**Course section:** Section 20 - Core Java extensions

**Prerequisites:** Chapter 132-keep-a-java-language-quick-reference - Keep a Java Language Quick Reference

**Core idea:** Use throw to report a failure and throws to declare checked exceptions that a caller must handle or pass along.

| [Previous: Keep a Java Language Quick Reference](132-keep-a-java-language-quick-reference.md) | [All chapters](../README.md) | [Next: Implement equals, hashCode, and toString](134-implement-equals-hashcode-and-tostring.md) |
| --- | :---: | ---: |

## Throw an exception at the failure point

The `throw` statement sends an exception object through the current call path. Use an exception type that describes the problem. `IllegalArgumentException` is common when a caller supplies an invalid argument.

```java
if (quantity < 0) {
    throw new IllegalArgumentException("quantity cannot be negative");
}
```

## Declare checked exceptions with throws

A method that may let a checked exception escape must catch it or declare it in a `throws` clause. The caller must then handle it or declare it too. Unchecked exceptions, including RuntimeException subclasses, do not require this declaration.

Use a declaration when the method cannot sensibly recover and the caller can choose what to do.

## Create a custom exception

Extend Exception for a checked exception or RuntimeException for an unchecked exception. Add a useful message and use the exception where it makes the program contract clearer. Do not create a custom type for every minor condition.

Catch only when you can recover, add context, or present a useful result. Otherwise, let the exception propagate to a suitable boundary.

## Solved review questions

1. **What does throw do?**

   It throws a particular exception object and transfers control to a matching handler or caller.

2. **What does throws do?**

   It declares exception types a method may pass to its caller.

3. **Does an unchecked exception need to be declared with throws?**

   No, although it can be declared for documentation.

## Solved exercises

1. **Reject a negative age argument.**

   Throw `new IllegalArgumentException("age cannot be negative")`.

2. **How can a method pass an IOException to its caller?**

   Declare `throws IOException` in the method signature.

3. **Which parent should a custom checked exception extend?**

   Exception.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class InvalidScoreException extends Exception {
    InvalidScoreException(String message) {
        super(message);
    }
}

class ScoreValidator {
    static void validate(int score) throws InvalidScoreException {
        if (score < 0 || score > 100) {
            throw new InvalidScoreException("score must be from 0 to 100");
        }
    }

    public static void main(String[] args) {
        try {
            validate(108);
            System.out.println("Score accepted");
        } catch (InvalidScoreException exception) {
            System.out.println("Cannot save score: " + exception.getMessage());
        }
    }
}
```

| [Previous: Keep a Java Language Quick Reference](132-keep-a-java-language-quick-reference.md) | [All chapters](../README.md) | [Next: Implement equals, hashCode, and toString](134-implement-equals-hashcode-and-tostring.md) |
| --- | :---: | ---: |
## References

- [Exceptions](https://dev.java/learn/exceptions/)
