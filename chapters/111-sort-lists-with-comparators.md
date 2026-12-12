# 111 - Sort Lists with Comparators

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 110-use-linkedlist-for-sequential-updates - Use LinkedList for Sequential Updates

**Core idea:** Sort a modifiable list naturally or provide a Comparator that defines the order you need.

| [Previous: Use LinkedList for Sequential Updates](110-use-linkedlist-for-sequential-updates.md) | [All chapters](../README.md) | [Next: Use Sets for Unique Values](112-use-sets-for-unique-values.md) |
| --- | :---: | ---: |

## Natural order and list sorting

`list.sort(null)` uses the elements' natural ordering when they implement Comparable. `Collections.sort(list)` is another way to sort naturally. Sorting changes the list itself, so the list must support modification.

Strings sort lexicographically, and numbers sort from smallest to largest.

## Provide a Comparator

A Comparator defines how two values should be ordered. Use `Comparator.comparing` for a field or `Comparator.comparingInt` for an integer field. Add `reversed()` for descending order.

```java
names.sort(Comparator.comparingInt(String::length));
```

## Sort copies when preserving input matters

If the original order must stay unchanged, create a mutable copy and sort that copy. `List.of` returns an unmodifiable list, so sort a new `ArrayList` built from it.

## Solved review questions

1. **Does List.sort reorder the list in place?**

   Yes.

2. **What type defines custom ordering?**

   Comparator.

3. **Can a List.of result be sorted directly?**

   No, it is unmodifiable. Make a mutable copy first.

## Solved exercises

1. **Sort words by length, shortest first.**

   Use `words.sort(Comparator.comparingInt(String::length))`.

2. **Sort integers from largest to smallest.**

   Use `numbers.sort(Comparator.reverseOrder())`.

3. **How do you keep an input list unchanged?**

   Sort a mutable copy instead of the original list.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

class SortNames {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Zara", "Ari", "Mohan"));
        names.sort(Comparator.comparingInt(String::length)
            .thenComparing(Comparator.naturalOrder()));
        System.out.println("By length: " + names);

        names.sort(Comparator.reverseOrder());
        System.out.println("Reverse alphabetically: " + names);
    }
}
```

| [Previous: Use LinkedList for Sequential Updates](110-use-linkedlist-for-sequential-updates.md) | [All chapters](../README.md) | [Next: Use Sets for Unique Values](112-use-sets-for-unique-values.md) |
| --- | :---: | ---: |
## References

- [Comparator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)
