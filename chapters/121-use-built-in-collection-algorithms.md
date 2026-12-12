# 121 - Use Built-in Collection Algorithms

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 120-iterate-collections-safely - Iterate Collections Safely

**Core idea:** Use tested standard library algorithms for common collection tasks instead of rewriting familiar operations.

| [Previous: Iterate Collections Safely](120-iterate-collections-safely.md) | [All chapters](../README.md) |
| --- | :---: |

## Collections utility methods

`Collections` provides helpers such as `sort`, `reverse`, `shuffle`, `min`, `max`, `frequency`, and `binarySearch`. Many methods work on Lists and modify them, so use a mutable list when needed.

`Collections` is different from the `Collection` interface.

## Know algorithm requirements

`binarySearch` requires the list to be sorted using the same ordering before searching. If the target is absent, it returns a negative value that encodes the insertion point. `min` and `max` require comparable values or a comparator.

Read each method's contract rather than guessing its behavior.

## Use the standard library appropriately

Standard algorithms reduce code and benefit from well-tested implementations. For arrays, the separate `Arrays` utility class supplies array helpers. Choose a comparator when natural ordering does not represent the desired sort.

## Solved review questions

1. **What must be true before using binarySearch on a list?**

   The list must already be sorted according to the same ordering.

2. **Which helper changes list order to the reverse?**

   `Collections.reverse(list)`.

3. **Which utility class provides array-specific sorting methods?**

   `Arrays`.

## Solved exercises

1. **Sort a mutable list of integers ascending.**

   Call `Collections.sort(numbers)`.

2. **Find how many times `"kiwi"` occurs in a list.**

   Call `Collections.frequency(fruits, "kiwi")`.

3. **What does binarySearch return when the item is absent?**

   A negative number encoding the insertion point.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class CollectionAlgorithms {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(42, 18, 42, 75, 30));
        Collections.sort(scores);
        System.out.println("Sorted: " + scores);
        System.out.println("Minimum: " + Collections.min(scores));
        System.out.println("Maximum: " + Collections.max(scores));
        System.out.println("42 occurs: " + Collections.frequency(scores, 42));

        int position = Collections.binarySearch(scores, 30);
        System.out.println("30 found at index: " + position);
    }
}
```

| [Previous: Iterate Collections Safely](120-iterate-collections-safely.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Collections utility class](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html)
