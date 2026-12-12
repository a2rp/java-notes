# 122 - Use Java Wrapper Classes

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 121-use-built-in-collection-algorithms - Use Built-in Collection Algorithms

**Core idea:** Use wrapper classes when an object is needed for a primitive value, especially with collections and APIs that work with objects.

| [Previous: Use Built-in Collection Algorithms](121-use-built-in-collection-algorithms.md) | [All chapters](../README.md) | [Next: Write Reusable Code with Generics](123-write-reusable-code-with-generics.md) |
| --- | :---: | ---: |

## Primitive values and wrappers

Java has primitive types such as `int`, `double`, `boolean`, and `char`. Their wrapper classes are Integer, Double, Boolean, and Character. Other pairs include byte and Byte, short and Short, long and Long, and float and Float.

Collections store objects, so use `List<Integer>` rather than `List<int>`. Java boxes an int into an Integer when needed and unboxes Integer back to int in many contexts.

## Parse and convert values

Use methods such as `Integer.parseInt("42")` to get a primitive int and `Integer.valueOf("42")` to get an Integer. Parsing invalid text throws NumberFormatException. Wrapper types also provide useful constants and conversion methods, such as `Integer.MAX_VALUE` and `Double.parseDouble`.

## Avoid wrapper pitfalls

A wrapper reference can be null, while a primitive cannot. Unboxing null throws NullPointerException. Compare wrapper values with `equals` for value equality, not `==`, which tests whether references are identical.

Use primitives for ordinary numeric calculations unless an object is needed or null has meaningful semantics.

## Solved review questions

1. **Why use List<Integer> instead of List<int>?**

   Generic type arguments must be reference types, so the wrapper Integer is used.

2. **What exception can parsing `"four"` as an integer throw?**

   NumberFormatException.

3. **What does `==` compare for two Integer references?**

   Whether they refer to the same object, not reliably whether their numeric values match.

## Solved exercises

1. **Convert String `"27"` to a primitive integer.**

   Use `Integer.parseInt("27")`.

2. **What can happen when Java unboxes a null Integer?**

   It throws NullPointerException.

3. **Compare two wrapper values by value.**

   Use `first.equals(second)` after ensuring first is not null, or use a null-safe comparison.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.List;

class WrapperTotals {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>();
        scores.add(82);
        scores.add(Integer.valueOf("91"));
        scores.add(76);

        int total = 0;
        for (Integer score : scores) {
            total += score;
        }
        System.out.println("Total: " + total);
        System.out.println("Integer limit: " + Integer.MAX_VALUE);
    }
}
```

| [Previous: Use Built-in Collection Algorithms](121-use-built-in-collection-algorithms.md) | [All chapters](../README.md) | [Next: Write Reusable Code with Generics](123-write-reusable-code-with-generics.md) |
| --- | :---: | ---: |
## References

- [Wrapper classes](https://dev.java/learn/language-basics/)
