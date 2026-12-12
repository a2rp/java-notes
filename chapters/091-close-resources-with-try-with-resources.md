# 091 - Close Resources with try-with-resources

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 090-handle-different-exceptions - Handle Different Exceptions

**Core idea:** Try-with-resources closes objects that implement AutoCloseable, even when an operation throws an exception.

| [Previous: Handle Different Exceptions](090-handle-different-exceptions.md) | [All chapters](../README.md) | [Next: Test Programs with Cases](094-test-programs-with-cases.md) |
| --- | :---: | ---: |

## Why resources need closing

Files, streams, readers, writers, and some database objects use operating-system resources. Closing them releases those resources and can flush pending output. Forgetting to close may keep files locked or lose buffered data.

Java's try-with-resources syntax automatically closes each declared resource when control leaves the block.

## Declare resources in the try header

A resource must implement `AutoCloseable` (or `Closeable`). Declare it in parentheses and use it inside the body:

```java
try (var reader = java.nio.file.Files.newBufferedReader(path)) {
    System.out.println(reader.readLine());
}
```

This syntax has been available since Java 7. When several resources are declared, Java closes them in reverse declaration order.

## Avoid closing shared resources

Do not close a resource that the surrounding application still needs. For example, a method that receives `System.in` should not close it casually. Prefer try-with-resources for resources created and owned by the current scope.

If the main operation and close operation both fail, Java retains the main failure and records close failures as suppressed exceptions. Beginners can usually rely on the automatic behavior without handling that detail manually.

## Solved review questions

1. **What interface must a try-with-resources object support?**

   AutoCloseable, or its subinterface Closeable.

2. **When does Java close a declared resource?**

   When execution leaves the try block, including when an exception occurs.

3. **In what order are multiple resources closed?**

   In reverse order from how they were declared.

## Solved exercises

1. **Rewrite a manually closed reader using try-with-resources.**

   Use `try (BufferedReader reader = Files.newBufferedReader(path)) { ... }`; remove the separate `close()` call.

2. **Should a method close a reader passed in by its caller?**

   Only if its ownership contract says the method owns it. Usually the creator closes it.

3. **What happens if code returns from inside the try body?**

   The resource is still closed before the method returns.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;

class ReadWithAutomaticClose {
    static String firstLine(String text) throws IOException {
        try (BufferedReader reader = new BufferedReader(new StringReader(text))) {
            return reader.readLine();
        }
    }

    public static void main(String[] args) throws IOException {
        System.out.println(firstLine("First line\nSecond line"));
    }
}
```

| [Previous: Handle Different Exceptions](090-handle-different-exceptions.md) | [All chapters](../README.md) | [Next: Test Programs with Cases](094-test-programs-with-cases.md) |
| --- | :---: | ---: |
## References

- [Try-with-resources statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
