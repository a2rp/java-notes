# 107 - Understand the Java Collections Framework

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 106-choose-data-structures-for-the-job - Choose Data Structures for the Job

**Core idea:** Use collection interfaces for shared behavior, concrete classes for storage behavior, and Collections for common utility algorithms.

| [Previous: Choose Data Structures for the Job](106-choose-data-structures-for-the-job.md) | [All chapters](../README.md) | [Next: Work with Java Lists](108-work-with-java-lists.md) |
| --- | :---: | ---: |

## Interfaces and implementations

The Collections Framework provides interfaces such as Collection, List, Set, Queue, and Map, along with implementations such as ArrayList, HashSet, and TreeMap. Map is part of the framework but does not extend Collection because it stores key-value pairs.

Code against the interface when the caller needs behavior rather than a specific implementation.

## Collection versus Collections

`Collection` is an interface for groups of elements. `Collections` is a utility class with static helpers such as `sort`, `reverse`, `shuffle`, and `max`. The similarly named types serve different purposes.

## Use generics and immutable factories

Generics give compile-time type checks: `List<Integer>` accepts Integer values. `List.of(...)` creates a fixed, unmodifiable list; attempts to add or remove elements throw UnsupportedOperationException. Use a mutable implementation when changes are needed.

## Solved review questions

1. **Does Map extend Collection?**

   No. Map stores key-value mappings and has its own interface.

2. **What is Collections.sort used for?**

   It sorts a modifiable list using natural ordering or a supplied comparator.

3. **Can you add an item to a List.of result?**

   No. The list is unmodifiable.

## Solved exercises

1. **Declare a mutable list of integers using an interface variable.**

   `List<Integer> values = new ArrayList<>();`

2. **Choose the correct name for the sorting helper class: Collection or Collections?**

   Collections.

3. **What happens if you call clear on List.of("a")?**

   It throws UnsupportedOperationException.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class CollectionsFrameworkDemo {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Mira", "Asha", "Dev"));
        Collections.sort(names);
        System.out.println(names);
        Collections.reverse(names);
        System.out.println(names);
    }
}
```

| [Previous: Choose Data Structures for the Job](106-choose-data-structures-for-the-job.md) | [All chapters](../README.md) | [Next: Work with Java Lists](108-work-with-java-lists.md) |
| --- | :---: | ---: |
## References

- [Collections framework](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/doc-files/coll-index.html)
