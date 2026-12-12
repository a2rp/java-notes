# 106 - Choose Data Structures for the Job

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 105-write-text-efficiently-with-bufferedwriter - Write Text with BufferedWriter

**Core idea:** Select a data structure by how your program needs to access, add, remove, find, and order its data.

| [Previous: Write Text with BufferedWriter](105-write-text-efficiently-with-bufferedwriter.md) | [All chapters](../README.md) | [Next: Understand the Java Collections Framework](107-understand-the-java-collections-framework.md) |
| --- | :---: | ---: |

## Store related values together

A data structure organizes values so a program can work with them. A Java array has a fixed length and supports indexed access. A collection can grow or shrink and provides methods for common operations.

Examples: use an array for a fixed set of weekdays, an ArrayList for an editable shopping list, a Set for unique tags, and a Map for looking up a value by a key.

## Compare the common tradeoffs

A List keeps order and can contain duplicates. A Set enforces uniqueness. A Map associates keys with values. Hash-based implementations are designed for fast lookup on average but do not promise sorted iteration. Tree-based implementations maintain sorted order. LinkedHash implementations retain insertion order.

Choose based on the behavior your program needs, not on an assumption that one class is always fastest.

## Model the data with types

Use generic types to state what a collection stores, such as `List<String>` or `Map<String, Integer>`. This helps the compiler catch mismatched values and makes intent clear.

Prefer the interface type for a variable when possible, then construct the implementation that fits: `List<String> names = new ArrayList<>();`.

## Solved review questions

1. **Which structure allows repeated values and preserves positional order?**

   A List.

2. **Which structure maps a unique key to a value?**

   A Map.

3. **What does `Set<String>` tell the reader?**

   The set stores String values without duplicate elements.

## Solved exercises

1. **Pick a structure for unique email addresses.**

   A Set<String>.

2. **Pick a structure for product ID to product name lookup.**

   A Map<String, String>.

3. **Pick a structure for a growing ordered queue of names where index access is needed.**

   A List, commonly an ArrayList.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

class PickADataStructure {
    public static void main(String[] args) {
        List<String> tasks = new ArrayList<>(List.of("Read", "Practice"));
        Set<String> tags = new HashSet<>(Set.of("java", "beginner"));
        Map<Integer, String> rooms = new HashMap<>();
        rooms.put(101, "Lab");

        System.out.println(tasks.get(0));
        System.out.println(tags.contains("java"));
        System.out.println(rooms.get(101));
    }
}
```

| [Previous: Write Text with BufferedWriter](105-write-text-efficiently-with-bufferedwriter.md) | [All chapters](../README.md) | [Next: Understand the Java Collections Framework](107-understand-the-java-collections-framework.md) |
| --- | :---: | ---: |
## References

- [Collections framework overview](https://dev.java/learn/api/collections-framework/)
