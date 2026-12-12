# 114 - Keep Values Sorted with TreeSet

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 113-store-unique-values-with-hashset - Store Unique Values with HashSet

**Core idea:** Use TreeSet when values must stay unique and iteration should follow natural or comparator-defined order.

| [Previous: Store Unique Values with HashSet](113-store-unique-values-with-hashset.md) | [All chapters](../README.md) | [Next: Preserve Insertion Order with LinkedHashSet](115-preserve-insertion-order-with-linkedhashset.md) |
| --- | :---: | ---: |

## Sorted unique values

`TreeSet<E>` implements NavigableSet and Set. It removes duplicates and iterates in sorted order. Natural order requires elements to be Comparable, such as String or Integer.

Add values with `add`, check membership with `contains`, and inspect smallest or largest values with `first` and `last` when the set is not empty.

## Choose custom ordering

Pass a Comparator to the constructor when the default order is not suitable. For example, `new TreeSet<>(Comparator.comparingInt(String::length))` orders by length. If distinct values compare as zero, TreeSet treats them as the same sorted-set element, so choose tie-breakers where necessary.

## Use range operations

NavigableSet includes operations such as `lower`, `floor`, `ceiling`, `higher`, and range views. These help find nearby values without manually scanning all elements. A range view is backed by the set, so changes can be reflected in both views.

## Solved review questions

1. **What two properties does TreeSet provide?**

   Unique values and sorted iteration.

2. **What happens if a comparator compares two different values as zero?**

   TreeSet treats them as equivalent for membership and stores only one.

3. **What does ceiling(value) find?**

   The least element greater than or equal to the given value, or null if none exists.

## Solved exercises

1. **Add 8, 3, 5 to a TreeSet<Integer>. What is iteration order?**

   3, 5, 8.

2. **Create a reverse-order TreeSet of integers.**

   `new TreeSet<>(Comparator.reverseOrder())`.

3. **Check whether a set is empty before calling first?**

   Yes, because first throws NoSuchElementException on an empty set.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.Comparator;
import java.util.TreeSet;

class SortedScores {
    public static void main(String[] args) {
        TreeSet<Integer> scores = new TreeSet<>();
        scores.add(72);
        scores.add(95);
        scores.add(84);
        scores.add(84);

        System.out.println(scores);
        System.out.println("First score at least 80: " + scores.ceiling(80));
        System.out.println("Highest score: " + scores.last());

        TreeSet<String> byLength = new TreeSet<>(
            Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder())
        );
        byLength.add("oak");
        byLength.add("maple");
        byLength.add("ash");
        System.out.println(byLength);
    }
}
```

| [Previous: Store Unique Values with HashSet](113-store-unique-values-with-hashset.md) | [All chapters](../README.md) | [Next: Preserve Insertion Order with LinkedHashSet](115-preserve-insertion-order-with-linkedhashset.md) |
| --- | :---: | ---: |
## References

- [TreeSet API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)
