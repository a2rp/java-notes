# 118 - Sort Map Keys with TreeMap

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 117-look-up-values-with-hashmap - Look Up Values with HashMap

**Core idea:** Use TreeMap when map entries should be iterated in sorted key order or queried by key ranges.

| [Previous: Look Up Values with HashMap](117-look-up-values-with-hashmap.md) | [All chapters](../README.md) | [Next: Preserve Map Insertion Order with LinkedHashMap](119-preserve-map-insertion-order-with-linkedhashmap.md) |
| --- | :---: | ---: |

## Sorted key mappings

`TreeMap<K, V>` implements NavigableMap and Map. It stores each key once and iterates entries in key order. Natural ordering requires comparable keys; a Comparator can define a custom order.

Values need not be sorted. The map's order is based on keys.

## Navigate around keys

NavigableMap methods include `firstKey`, `lastKey`, `lowerKey`, `floorKey`, `ceilingKey`, and `higherKey`. Range views such as `subMap` can focus on a key interval.

Natural-order TreeMap does not accept null keys. Choose non-null, consistently comparable keys.

## Compare with other maps

HashMap is useful when ordering is irrelevant. LinkedHashMap retains insertion order. TreeMap maintains sorted-key order and pays for that ordering behavior.

## Solved review questions

1. **What is sorted in a TreeMap?**

   Its keys, and therefore its entry iteration order.

2. **Does TreeMap sort values?**

   No.

3. **What does ceilingKey find?**

   The least key greater than or equal to the requested key, or null if no such key exists.

## Solved exercises

1. **Insert keys 30, 10, 20 in a natural-order TreeMap. What key order is iterated?**

   10, 20, 30.

2. **Choose a map for insertion-order iteration.**

   LinkedHashMap.

3. **Can two entries have equal keys?**

   No. A new value for an existing key replaces its old value.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.Map;
import java.util.TreeMap;

class SortedInventory {
    public static void main(String[] args) {
        TreeMap<Integer, String> items = new TreeMap<>();
        items.put(40, "Lamp");
        items.put(10, "Mug");
        items.put(25, "Notebook");

        for (Map.Entry<Integer, String> entry : items.entrySet()) {
            System.out.println(entry.getKey() + " -> " + entry.getValue());
        }
        System.out.println("At or after 20: " + items.ceilingKey(20));
    }
}
```

| [Previous: Look Up Values with HashMap](117-look-up-values-with-hashmap.md) | [All chapters](../README.md) | [Next: Preserve Map Insertion Order with LinkedHashMap](119-preserve-map-insertion-order-with-linkedhashmap.md) |
| --- | :---: | ---: |
## References

- [TreeMap API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
