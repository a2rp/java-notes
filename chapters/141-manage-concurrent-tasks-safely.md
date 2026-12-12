# 141 - Manage Concurrent Tasks Safely

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 140-use-modern-java-language-features - Use Modern Java Language Features

**Core idea:** Use executor services to manage tasks, collect results with Future, and coordinate shared state safely.

| [Previous: Use Modern Java Language Features](140-use-modern-java-language-features.md) | [All chapters](../README.md) | [Next: Format and Parse Java Dates and Times](142-format-and-parse-java-dates-and-times.md) |
| --- | :---: | ---: |

## Submit work to an ExecutorService

Creating a new Thread for every task can make lifecycle management difficult. An ExecutorService accepts Runnable or Callable tasks and manages a pool of worker threads. Callable can return a value or throw a checked exception.

`submit` returns a Future that represents a pending result. Calling `get()` waits until the task completes and returns the value, or reports a failure.

## Shut down the executor

Call `shutdown()` when no more tasks will be submitted. A process should not leave non-daemon worker threads running unintentionally. Use `awaitTermination` with a timeout where graceful waiting is needed, then `shutdownNow` if the application must request cancellation.

## Make shared data safe

Tasks can run at the same time and observe shared state in unpredictable orders. Prefer immutable input and task-local results. For shared counters, use atomic classes; for compound updates, use synchronized blocks, locks, or concurrent collections as appropriate.

Cancellation and interruption are cooperative. A task should check interruption or let InterruptedException propagate when possible.

## Solved review questions

1. **What does submit return?**

   A Future representing the task's eventual result or completion.

2. **What should an application call after it stops submitting tasks?**

   `shutdown()`.

3. **Does ExecutorService make arbitrary shared mutable data safe?**

   No. Shared state still needs suitable coordination.

## Solved exercises

1. **Which task type returns a value?**

   Callable.

2. **How can a caller wait for a Future result?**

   Call `future.get()`.

3. **Name a safe counter for concurrent increments.**

   AtomicInteger.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class ExecutorTasks {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);
        try {
            Callable<Integer> calculation = () -> 21 * 2;
            Future<Integer> result = executor.submit(calculation);
            System.out.println("Result: " + result.get());
        } finally {
            executor.shutdown();
        }
    }
}
```

| [Previous: Use Modern Java Language Features](140-use-modern-java-language-features.md) | [All chapters](../README.md) | [Next: Format and Parse Java Dates and Times](142-format-and-parse-java-dates-and-times.md) |
| --- | :---: | ---: |
## References

- [Java concurrency tutorial](https://dev.java/learn/concurrency/)
