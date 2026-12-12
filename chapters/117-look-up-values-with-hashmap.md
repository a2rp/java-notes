# 117 - Look Up Values with HashMap

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 116-map-keys-to-values-in-java - Map Keys to Values in Java

**Core idea:** Use HashMap for key-value lookup when key ordering is not required.

| [Previous: Map Keys to Values in Java](116-map-keys-to-values-in-java.md) | [All chapters](../README.md) | [Next: Sort Map Keys with TreeMap](118-sort-map-keys-with-treemap.md) |
| --- | :---: | ---: |

## Create and update mappings

`HashMap<K, V>` implements Map. Call `put` to add or replace a mapping, `get` to retrieve, and `remove` to delete. Keys are unique according to equality and hashing; values can repeat.

## Count occurrences with merge

`merge(key, value, function)` is useful for counting. It inserts a missing key with the provided value, or combines the current value and new value with the function.

```java
counts.merge(word, 1, Integer::sum);
```

## Do not rely on iteration order

HashMap does not promise sorted or insertion order. If an ordered result is required, use TreeMap or LinkedHashMap. Hash-based performance depends on good hash distribution and correct equals/hashCode behavior.

## Solved review questions

1. **Does HashMap sort keys?**

   No.

2. **What does put do if a key already exists?**

   It replaces the old value and returns the previous value.

3. **What is merge useful for?**

   Combining a new value with an existing mapping, such as incrementing a count.

## Solved exercises

1. **Increment a word count for key `"sun"`.**

   Call `counts.merge("sun", 1, Integer::sum)`.

2. **Need the keys displayed alphabetically. Is HashMap appropriate?**

   No. Use TreeMap or sort the keys separately.

3. **What should custom key types implement consistently?**

   equals and hashCode.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashMap;
import java.util.Map;

class WordFrequency {
    public static void main(String[] args) {
        String[] words = {"sun", "rain", "sun", "wind", "rain", "sun"};
        Map<String, Integer> counts = new HashMap<>();

        for (String word : words) {
            counts.merge(word, 1, Integer::sum);
        }
        System.out.println(counts);
        System.out.println("Sun count: " + counts.get("sun"));
    }
}
```

| [Previous: Map Keys to Values in Java](116-map-keys-to-values-in-java.md) | [All chapters](../README.md) | [Next: Sort Map Keys with TreeMap](118-sort-map-keys-with-treemap.md) |
| --- | :---: | ---: |
## References

- [HashMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)
