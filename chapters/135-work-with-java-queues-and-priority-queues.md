# 135 - Work with Java Queues and Priority Queues

**Course section:** Section 20 - Core Java extensions

**Prerequisites:** Chapter 134-implement-equals-hashcode-and-tostring - Implement equals, hashCode, and toString

**Core idea:** Choose a queue for first-in, first-out processing, a deque for both ends, or a priority queue for priority-based retrieval.

| [Previous: Implement equals, hashCode, and toString](134-implement-equals-hashcode-and-tostring.md) | [All chapters](../README.md) | [Next: Understand Big O and Basic Search](136-understand-big-o-and-basic-search.md) |
| --- | :---: | ---: |

## Queue and Deque

Queue typically offers `offer`, `peek`, and `poll`: add an item, inspect the head, or remove the head. Deque supports both ends and can act as a queue or stack. ArrayDeque is a useful general-purpose deque and does not allow null elements.

## PriorityQueue

PriorityQueue retrieves the least element according to natural ordering or a Comparator. `peek` inspects the next priority and `poll` removes it. Iterating a PriorityQueue does not promise sorted order; repeatedly polling produces priority order.

## Select the operation by meaning

Use `offer` and `poll` for queue-style code that handles capacity or absence through return values. `add` and `remove` can throw on failure or emptiness. Do not choose a queue just because the task has a list of items; use one when processing order is important.

## Solved review questions

1. **What does poll return when a queue is empty?**

   It returns null.

2. **Does iterating a PriorityQueue produce sorted output?**

   No. Poll elements to retrieve them in priority order.

3. **What interface supports adding and removing at both ends?**

   Deque.

## Solved exercises

1. **Model customers served in arrival order.**

   Use a Queue such as `ArrayDeque`, adding at the tail and polling from the head.

2. **Create a minimum-first priority queue of integers.**

   Use `new PriorityQueue<Integer>()`.

3. **Can ArrayDeque contain null?**

   No.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayDeque;
import java.util.PriorityQueue;
import java.util.Queue;

class QueueExamples {
    public static void main(String[] args) {
        Queue<String> arrivals = new ArrayDeque<>();
        arrivals.offer("Asha");
        arrivals.offer("Milan");
        System.out.println("Now serving: " + arrivals.poll());

        Queue<Integer> priorities = new PriorityQueue<>();
        priorities.offer(30);
        priorities.offer(10);
        priorities.offer(20);
        while (!priorities.isEmpty()) {
            System.out.println("Next priority: " + priorities.poll());
        }
    }
}
```

| [Previous: Implement equals, hashCode, and toString](134-implement-equals-hashcode-and-tostring.md) | [All chapters](../README.md) | [Next: Understand Big O and Basic Search](136-understand-big-o-and-basic-search.md) |
| --- | :---: | ---: |
## References

- [Queue and PriorityQueue APIs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Queue.html)
