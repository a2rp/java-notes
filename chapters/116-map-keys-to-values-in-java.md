# 116 - Map Keys to Values in Java

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 115-preserve-insertion-order-with-linkedhashset - Preserve Insertion Order with LinkedHashSet

**Core idea:** Use Map when each key identifies a value, and choose a map implementation based on lookup and ordering needs.

| [Previous: Preserve Insertion Order with LinkedHashSet](115-preserve-insertion-order-with-linkedhashset.md) | [All chapters](../README.md) | [Next: Look Up Values with HashMap](117-look-up-values-with-hashmap.md) |
| --- | :---: | ---: |

## Map fundamentals

A Map stores key-value pairs. Keys are unique; a later `put` for an existing key replaces its value. Values may repeat. Use `get`, `put`, `containsKey`, `remove`, `keySet`, `values`, or `entrySet` to work with mappings.

## Distinguish a missing key from a null value

`get(key)` returns null when the key is absent, but null can also be a stored value in some implementations. Use `containsKey` when that distinction matters, or use `getOrDefault` when a fallback is appropriate.

## Iterate over mappings

Use `entrySet()` when you need both key and value. For each entry, call `getKey()` and `getValue()`. Map iteration order depends on the selected implementation; the Map interface itself promises no ordering.

## Solved review questions

1. **Can a Map contain the same key twice?**

   No. Putting the same key again replaces its mapped value.

2. **How do you distinguish an absent key from a stored null value?**

   Use `containsKey` when the map permits null values.

3. **Which view is convenient when both keys and values are needed?**

   `entrySet()`.

## Solved exercises

1. **Store `"tea"` under key `"drink"`.**

   Call `map.put("drink", "tea")`.

2. **What does getOrDefault return if a key is missing?**

   The default value passed to the method.

3. **Does Map promise iteration order?**

   No. The implementation determines ordering behavior.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashMap;
import java.util.Map;

class StockLookup {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>();
        stock.put("pens", 12);
        stock.put("notebooks", 7);
        stock.put("pens", 15);

        for (Map.Entry<String, Integer> entry : stock.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
        System.out.println("Markers: " + stock.getOrDefault("markers", 0));
    }
}
```

| [Previous: Preserve Insertion Order with LinkedHashSet](115-preserve-insertion-order-with-linkedhashset.md) | [All chapters](../README.md) | [Next: Look Up Values with HashMap](117-look-up-values-with-hashmap.md) |
| --- | :---: | ---: |
## References

- [Map interface](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html)
