# 115 - Preserve Insertion Order with LinkedHashSet

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 114-keep-values-sorted-with-treeset - Keep Values Sorted with TreeSet

**Core idea:** Use LinkedHashSet to store unique elements while iterating in the order they were first inserted.

| [Previous: Keep Values Sorted with TreeSet](114-keep-values-sorted-with-treeset.md) | [All chapters](../README.md) | [Next: Map Keys to Values in Java](116-map-keys-to-values-in-java.md) |
| --- | :---: | ---: |

## Uniqueness with predictable iteration

`LinkedHashSet<E>` implements Set and remembers insertion order. Adding a value already present has no effect and does not create a second copy. Iteration follows the order in which distinct values were first added.

## Choose it when display order matters

A LinkedHashSet is useful for removing duplicates while preserving the first-seen order, such as a list of recently encountered tags. It does not sort values alphabetically; use TreeSet for sorted order.

It uses extra bookkeeping compared with a HashSet, so select it when predictable insertion-order iteration is useful.

## Equality still defines duplicates

As with other sets, equality and hash codes determine whether values are duplicates. For custom classes, implement equals and hashCode consistently.

## Solved review questions

1. **Does LinkedHashSet sort its elements?**

   No. It preserves insertion order.

2. **What happens to insertion order when a duplicate is added?**

   The existing element remains in its original position.

3. **Which implementation suits sorted unique values?**

   TreeSet.

## Solved exercises

1. **Insert `"b", "a", "b"`. What is the iteration sequence?**

   `b`, then `a`.

2. **Choose a set to retain first-seen order while deduplicating.**

   LinkedHashSet.

3. **Will a custom type deduplicate correctly without suitable equals and hashCode?**

   Not necessarily. Implement them to reflect logical equality.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.LinkedHashSet;
import java.util.Set;

class FirstSeenTags {
    public static void main(String[] args) {
        Set<String> tags = new LinkedHashSet<>();
        tags.add("java");
        tags.add("collections");
        tags.add("java");
        tags.add("practice");

        for (String tag : tags) {
            System.out.println(tag);
        }
    }
}
```

| [Previous: Keep Values Sorted with TreeSet](114-keep-values-sorted-with-treeset.md) | [All chapters](../README.md) | [Next: Map Keys to Values in Java](116-map-keys-to-values-in-java.md) |
| --- | :---: | ---: |
## References

- [LinkedHashSet API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashSet.html)
