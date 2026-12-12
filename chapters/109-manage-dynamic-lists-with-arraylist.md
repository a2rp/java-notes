# 109 - Manage Dynamic Lists with ArrayList

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 108-work-with-java-lists - Work with Java Lists

**Core idea:** Use ArrayList for a resizable sequence with convenient indexed access and frequent iteration.

| [Previous: Work with Java Lists](108-work-with-java-lists.md) | [All chapters](../README.md) | [Next: Use LinkedList for Sequential Updates](110-use-linkedlist-for-sequential-updates.md) |
| --- | :---: | ---: |

## Create a resizable list

ArrayList implements List and grows as elements are added. Create one with `new ArrayList<>()`, or initialize it from existing values with `new ArrayList<>(List.of(...))`.

Its size is the number of stored elements, not its internal capacity. You can request an initial capacity when you have a useful estimate, but ordinary code rarely needs to.

## Add, read, and remove elements

Use `add`, `get`, `set`, and `remove`. Appending is commonly efficient. Inserting near the beginning or middle can shift later elements, so repeated front insertions may not suit this structure.

`clear()` removes all elements. `isEmpty()` checks whether any remain.

## Choose ArrayList for common use

ArrayList is a sensible default for many List uses because it provides direct indexed reads and good iteration behavior. If a workload inserts or removes frequently at both ends, another structure may better match that access pattern.

## Solved review questions

1. **Does ArrayList have a fixed length?**

   No. It resizes as elements are added or removed.

2. **What is the difference between size and capacity?**

   Size counts stored elements; capacity is internal storage space.

3. **What is a common cost of inserting at index 0?**

   Existing elements must shift to make room.

## Solved exercises

1. **Initialize an ArrayList with "Red" and "Blue".**

   `new ArrayList<>(List.of("Red", "Blue"))`.

2. **Which method checks whether the list has no items?**

   `isEmpty()`.

3. **Use an ArrayList for frequent indexed lookup or repeated front insertion?**

   Frequent indexed lookup. Repeated front insertion causes shifting.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.List;

class ReadingQueue {
    public static void main(String[] args) {
        List<String> books = new ArrayList<>(List.of("Dawn", "River"));
        books.add("Forest");
        books.add(1, "Cloud");
        books.remove("River");

        System.out.println("Next book: " + books.get(0));
        System.out.println("Total books: " + books.size());
        System.out.println(books);
    }
}
```

| [Previous: Work with Java Lists](108-work-with-java-lists.md) | [All chapters](../README.md) | [Next: Use LinkedList for Sequential Updates](110-use-linkedlist-for-sequential-updates.md) |
| --- | :---: | ---: |
## References

- [ArrayList API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html)
