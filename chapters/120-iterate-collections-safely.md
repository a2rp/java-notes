# 120 - Iterate Collections Safely

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 119-preserve-map-insertion-order-with-linkedhashmap - Preserve Map Insertion Order with LinkedHashMap

**Core idea:** Use Iterator when traversal needs explicit control or safe removal of the current element.

| [Previous: Preserve Map Insertion Order with LinkedHashMap](119-preserve-map-insertion-order-with-linkedhashmap.md) | [All chapters](../README.md) | [Next: Use Built-in Collection Algorithms](121-use-built-in-collection-algorithms.md) |
| --- | :---: | ---: |

## Iterator operations

An Iterator provides `hasNext()` and `next()` for traversal. Call `hasNext` before `next` to avoid NoSuchElementException. Lists also support indexed loops and for-each, but an iterator works across many collection types.

## Remove while iterating

When a collection must be filtered during traversal, call `iterator.remove()` after `next()` for the current element. Do not structurally remove directly from the collection inside a for-each loop; many collections detect this and throw ConcurrentModificationException.

The iterator's remove operation is optional for some immutable collections and may throw UnsupportedOperationException.

## Prefer simple iteration when no removal is needed

A for-each loop is easier to read when only visiting items. Use Iterator when you need its removal operation or explicit traversal control. For maps, iterate over `entrySet()` when both key and value are needed.

## Solved review questions

1. **What does hasNext check?**

   Whether another element is available without advancing the iterator.

2. **How do you remove the current element safely during iteration?**

   Call `iterator.remove()` after calling `next()`.

3. **Can every iterator remove elements?**

   No. Some collections provide unmodifiable iterators.

## Solved exercises

1. **What exception can occur if a list is directly modified inside a for-each loop?**

   ConcurrentModificationException.

2. **What can next throw if there is no next element?**

   NoSuchElementException.

3. **Which is clearer for read-only traversal: for-each or explicit Iterator?**

   Usually for-each.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

class RemoveShortWords {
    public static void main(String[] args) {
        List<String> words = new ArrayList<>(List.of("tree", "an", "river", "up"));
        Iterator<String> iterator = words.iterator();

        while (iterator.hasNext()) {
            String word = iterator.next();
            if (word.length() < 3) {
                iterator.remove();
            }
        }
        System.out.println(words);
    }
}
```

| [Previous: Preserve Map Insertion Order with LinkedHashMap](119-preserve-map-insertion-order-with-linkedhashmap.md) | [All chapters](../README.md) | [Next: Use Built-in Collection Algorithms](121-use-built-in-collection-algorithms.md) |
| --- | :---: | ---: |
## References

- [Iterator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html)
