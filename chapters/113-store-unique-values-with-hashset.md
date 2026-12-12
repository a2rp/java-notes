# 113 - Store Unique Values with HashSet

**Course section:** Section 17 - Java collections and algorithms

**Prerequisites:** Chapter 112-use-sets-for-unique-values - Use Sets for Unique Values

**Core idea:** Use HashSet for uniqueness and membership checks when iteration order is not part of the requirement.

| [Previous: Use Sets for Unique Values](112-use-sets-for-unique-values.md) | [All chapters](../README.md) | [Next: Keep Values Sorted with TreeSet](114-keep-values-sorted-with-treeset.md) |
| --- | :---: | ---: |

## Create and use a HashSet

`HashSet<E>` implements Set and uses hashing to store unique values. Add values with `add`, check membership with `contains`, and remove with `remove`. These operations are typically fast on average, though exact performance depends on data and hashing.

## Do not rely on display order

HashSet makes no ordering promise. The output may look stable in one run and change after edits or across environments. If order is a requirement, select LinkedHashSet or TreeSet instead.

## Use stable keys

Hash-based membership depends on hashCode and equals. Strings and wrapper values work naturally. For your own class, equal objects must have the same hash code, and fields used for equality should not be mutated while an object is in the set.

## Solved review questions

1. **Does HashSet sort elements?**

   No.

2. **What does add return for a new value?**

   True.

3. **Can changing a field used in hashCode while the object is stored cause problems?**

   Yes. The set may no longer find the object in the bucket where it was placed.

## Solved exercises

1. **Use HashSet to remove duplicates from a list of strings.**

   Construct `new HashSet<>(list)`.

2. **Need predictable insertion order. Is HashSet suitable?**

   No. Use LinkedHashSet.

3. **Need sorted unique values. Is HashSet suitable?**

   No. Use TreeSet.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class RemoveRepeatedNames {
    public static void main(String[] args) {
        List<String> signups = List.of("Asha", "Milan", "Asha", "Ravi", "Milan");
        Set<String> unique = new HashSet<>(signups);

        System.out.println("Unique count: " + unique.size());
        System.out.println("Contains Ravi: " + unique.contains("Ravi"));
        for (String name : unique) {
            System.out.println(name);
        }
    }
}
```

| [Previous: Use Sets for Unique Values](112-use-sets-for-unique-values.md) | [All chapters](../README.md) | [Next: Keep Values Sorted with TreeSet](114-keep-values-sorted-with-treeset.md) |
| --- | :---: | ---: |
## References

- [HashSet API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html)
