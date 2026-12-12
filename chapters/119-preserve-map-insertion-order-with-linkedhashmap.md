# 119 - Preserve Map Insertion Order with LinkedHashMap

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 118-sort-map-keys-with-treemap - Sort Map Keys with TreeMap

**Core idea:** Use LinkedHashMap when a map should retain the order in which keys were first inserted.

| [Previous: Sort Map Keys with TreeMap](118-sort-map-keys-with-treemap.md) | [All chapters](../README.md) | [Next: Iterate Collections Safely](120-iterate-collections-safely.md) |
| --- | :---: | ---: |

## Remember first insertion order

`LinkedHashMap<K, V>` implements Map and preserves insertion order by default. Updating an existing key changes its value but does not move the key to a new position.

Use it when output should follow the order in which records were first added.

## Insertion order and access order

The standard constructor uses insertion order. A constructor option can instead use access order, moving entries when accessed. Access order can support a simple least-recently-used style cache, though a production cache also needs careful sizing and concurrency decisions.

## Choose a map by its contract

Use HashMap when no iteration order is required, TreeMap for sorted keys, and LinkedHashMap for insertion order. All retain unique keys and map each key to one value.

## Solved review questions

1. **What happens to key order when an existing value is replaced?**

   Its position remains the same in insertion-order mode.

2. **Does default LinkedHashMap sort keys?**

   No. It preserves their insertion order.

3. **What is access-order mode useful for?**

   Ordering entries by recent access, such as a basic cache policy.

## Solved exercises

1. **Insert `b`, `a`, then update `b`. What key iteration order remains?**

   `b`, then `a`.

2. **Which map should preserve the first-seen order of product codes?**

   LinkedHashMap.

3. **Need sorted keys instead. Which map should be used?**

   TreeMap.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.LinkedHashMap;
import java.util.Map;

class OrderedScores {
    public static void main(String[] args) {
        Map<String, Integer> scores = new LinkedHashMap<>();
        scores.put("Mira", 8);
        scores.put("Ari", 6);
        scores.put("Mira", 9);

        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
    }
}
```

| [Previous: Sort Map Keys with TreeMap](118-sort-map-keys-with-treemap.md) | [All chapters](../README.md) | [Next: Iterate Collections Safely](120-iterate-collections-safely.md) |
| --- | :---: | ---: |
## References

- [LinkedHashMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)
