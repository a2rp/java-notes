# 110 - Use LinkedList for Sequential Updates

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 109-manage-dynamic-lists-with-arraylist - Manage Dynamic Lists with ArrayList

**Core idea:** Use LinkedList as a List or Deque when operations at either end are central to the task.

| [Previous: Manage Dynamic Lists with ArrayList](109-manage-dynamic-lists-with-arraylist.md) | [All chapters](../README.md) | [Next: Sort Lists with Comparators](111-sort-lists-with-comparators.md) |
| --- | :---: | ---: |

## LinkedList behavior

`LinkedList<E>` implements both `List<E>` and `Deque<E>`. It preserves insertion order, allows duplicates, and supports adding or removing at either end with methods such as `addFirst`, `addLast`, `removeFirst`, and `removeLast`.

It is a linked structure rather than a contiguous array, so indexed access like `get(500)` requires walking through nodes.

## Use deque operations for ends

When treating a LinkedList as a queue, `addLast` and `removeFirst` model first-in, first-out behavior. For a stack-like use, `push` and `pop` operate at the front. Prefer the Deque interface when those are the operations your code needs.

## Compare workload, not class names

LinkedList is not automatically faster for every insertion or removal. Finding an index still requires traversal, and each node needs extra storage. ArrayList is often a better default for indexed access and iteration. Choose LinkedList when its endpoint operations and API make the code clearer.

## Solved review questions

1. **What two interfaces does LinkedList implement?**

   List and Deque.

2. **Is LinkedList efficient for frequent indexed reads?**

   No. Finding an index requires traversing the linked nodes.

3. **How can a LinkedList act as a FIFO queue?**

   Add at the tail and remove from the head, for example addLast and removeFirst.

## Solved exercises

1. **Add an item at the beginning of a LinkedList.**

   Call `addFirst(item)`.

2. **Which interface expresses queue and stack endpoint operations?**

   Deque.

3. **Should LinkedList be selected just because the word linked appears in the task?**

   No. Choose based on required operations and measurements when performance matters.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.Deque;
import java.util.LinkedList;

class LinkedQueueDemo {
    public static void main(String[] args) {
        Deque<String> queue = new LinkedList<>();
        queue.addLast("First");
        queue.addLast("Second");
        queue.addLast("Third");

        System.out.println("Serving: " + queue.removeFirst());
        System.out.println("Next: " + queue.peekFirst());
        System.out.println("Remaining: " + queue.size());
    }
}
```

| [Previous: Manage Dynamic Lists with ArrayList](109-manage-dynamic-lists-with-arraylist.md) | [All chapters](../README.md) | [Next: Sort Lists with Comparators](111-sort-lists-with-comparators.md) |
| --- | :---: | ---: |
## References

- [LinkedList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html)
