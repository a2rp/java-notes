# 108 - Work with Java Lists

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 107-understand-the-java-collections-framework - Understand the Java Collections Framework

**Core idea:** Use the List interface when element order and positional access matter and duplicate values are allowed.

| [Previous: Understand the Java Collections Framework](107-understand-the-java-collections-framework.md) | [All chapters](../README.md) | [Next: Manage Dynamic Lists with ArrayList](109-manage-dynamic-lists-with-arraylist.md) |
| --- | :---: | ---: |

## Create and access a list

A List stores elements in sequence. `get(index)` reads an element, `set(index, value)` replaces one, `add(value)` appends, and `size()` reports the current element count. Indexes begin at zero.

Adding at a particular index shifts later elements. Valid indexes for get and set run from zero through size minus one.

## Search, remove, and iterate

`contains` checks for an equal element, `indexOf` returns its first position or -1, and `remove(index)` removes by position. Be aware that `List<Integer>.remove(1)` selects the index overload; use `remove(Integer.valueOf(1))` to remove the value 1.

A for-each loop is a clear choice when reading every item. Avoid structurally changing a list during a for-each loop.

## Use a List interface

The List interface lets code work with different implementations. Lists preserve order and allow duplicates, but their implementations can differ in performance characteristics. Use the implementation that fits the expected operations.

## Solved review questions

1. **What is the first valid index of a non-empty list?**

   Zero.

2. **Can a List contain duplicates?**

   Yes.

3. **How do you remove Integer value 1 rather than index 1?**

   Call `remove(Integer.valueOf(1))`.

## Solved exercises

1. **What does indexOf return if an item is absent?**

   -1.

2. **How do you replace the second list item with "Tea"?**

   Call `list.set(1, "Tea")`.

3. **How many elements are in a list after adding three values and removing one?**

   Two, assuming the removal succeeded.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.List;

class ListBasics {
    public static void main(String[] args) {
        List<String> groceries = new ArrayList<>();
        groceries.add("Rice");
        groceries.add("Tea");
        groceries.add("Rice");
        groceries.set(1, "Green tea");
        groceries.remove("Rice");

        for (int index = 0; index < groceries.size(); index++) {
            System.out.println(index + ": " + groceries.get(index));
        }
    }
}
```

| [Previous: Understand the Java Collections Framework](107-understand-the-java-collections-framework.md) | [All chapters](../README.md) | [Next: Manage Dynamic Lists with ArrayList](109-manage-dynamic-lists-with-arraylist.md) |
| --- | :---: | ---: |
## References

- [List interface](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html)
