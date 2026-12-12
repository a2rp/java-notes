# 126 - Run Work with Java Threads

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 125-match-text-with-java-regex - Match Text with Java Regular Expressions

**Core idea:** Use Thread and Runnable to run work concurrently, and coordinate shared data and thread completion deliberately.

| [Previous: Match Text with Java Regular Expressions](125-match-text-with-java-regex.md) | [All chapters](../README.md) | [Next: Write Short Behaviors with Lambdas](127-write-short-behaviors-with-lambdas.md) |
| --- | :---: | ---: |

## Create and start a thread

A Runnable describes work; a Thread runs that work. Call `start()` to schedule a new thread. Calling `run()` directly is just an ordinary method call on the current thread.

```java
Thread worker = new Thread(() -> System.out.println("Working"));
worker.start();
```

## Wait for work and handle interruption

Call `join()` when the current thread needs to wait for another thread to finish. `join` can throw InterruptedException. Interruption is a cooperative signal; code should respond appropriately, often by restoring the interrupt flag when it cannot propagate the exception.

## Protect shared mutable state

Two threads updating the same unsynchronized variable can lose changes because operations such as `count++` involve multiple steps. Use synchronization, locks, or atomic classes such as AtomicInteger when shared state must be coordinated.

Concurrency makes execution order less predictable. Prefer higher-level tools such as ExecutorService for managing groups of tasks in larger applications.

## Solved review questions

1. **What starts a new thread: start or run?**

   `start()` starts a new thread; calling `run()` directly does not.

2. **Why is count++ unsafe for concurrent increments?**

   It is a read-modify-write operation and can interleave with another thread.

3. **What does join do?**

   It waits for the target thread to finish.

## Solved exercises

1. **Create a thread to print a message.**

   Pass a Runnable to `new Thread(...)` and call `start()`.

2. **Name an atomic class for an integer counter.**

   AtomicInteger.

3. **What should be considered when InterruptedException is caught but not propagated?**

   Restore the interrupt status with `Thread.currentThread().interrupt()` or otherwise handle the cancellation intentionally.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.concurrent.atomic.AtomicInteger;

class ThreadCounter {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger total = new AtomicInteger();
        Runnable addMany = () -> {
            for (int index = 0; index < 1000; index++) {
                total.incrementAndGet();
            }
        };

        Thread first = new Thread(addMany);
        Thread second = new Thread(addMany);
        first.start();
        second.start();
        first.join();
        second.join();

        System.out.println("Expected total: 2000");
        System.out.println("Actual total: " + total.get());
    }
}
```

| [Previous: Match Text with Java Regular Expressions](125-match-text-with-java-regex.md) | [All chapters](../README.md) | [Next: Write Short Behaviors with Lambdas](127-write-short-behaviors-with-lambdas.md) |
| --- | :---: | ---: |
## References

- [Thread API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
