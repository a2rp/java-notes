# 112 - Use Sets for Unique Values

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 111-sort-lists-with-comparators - Sort Lists with Comparators

**Core idea:** Use the Set interface when each value should appear at most once, then select an implementation for its ordering behavior.

| [Previous: Sort Lists with Comparators](111-sort-lists-with-comparators.md) | [All chapters](../README.md) | [Next: Store Unique Values with HashSet](113-store-unique-values-with-hashset.md) |
| --- | :---: | ---: |

## Set behavior

A Set stores unique elements. Adding an element already present does not create another copy. Set does not provide positional indexing like `get(0)`.

Use `add` to insert, `contains` to check, `remove` to delete, and `size` to count.

## Iteration order depends on implementation

The Set interface does not promise a universal iteration order. HashSet offers no sorted or insertion-order guarantee. TreeSet iterates in sorted order. LinkedHashSet retains insertion order.

Do not write code that depends on a HashSet's current printed order.

## Uniqueness and equality

For common immutable values such as String and Integer, equality is well-defined. For custom classes, a hash-based set relies on a consistent `equals` and `hashCode` implementation. If those methods do not represent logical identity, duplicate-looking objects may both be stored.

## Solved review questions

1. **Can Set retrieve the third element by index?**

   No. Set has no positional index operation.

2. **Does Set guarantee insertion order?**

   No. That depends on the concrete implementation, such as LinkedHashSet.

3. **What two methods matter for custom objects in a HashSet?**

   equals and hashCode.

## Solved exercises

1. **What does add return when the value was already present?**

   False, because the set did not change.

2. **Which Set implementation provides sorted order?**

   TreeSet.

3. **Which Set implementation keeps insertion order?**

   LinkedHashSet.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashSet;
import java.util.Set;

class UniqueTags {
    public static void main(String[] args) {
        Set<String> tags = new HashSet<>();
        System.out.println(tags.add("java"));
        System.out.println(tags.add("collections"));
        System.out.println(tags.add("java"));
        System.out.println("Unique tags: " + tags.size());
        System.out.println("Has java: " + tags.contains("java"));
    }
}
```

| [Previous: Sort Lists with Comparators](111-sort-lists-with-comparators.md) | [All chapters](../README.md) | [Next: Store Unique Values with HashSet](113-store-unique-values-with-hashset.md) |
| --- | :---: | ---: |
## References

- [Set interface](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Set.html)
