# 128 - Handle Optional Values Clearly

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 127-write-short-behaviors-with-lambdas - Write Short Behaviors with Lambdas

**Core idea:** Use Optional to represent a value that may be absent and to make a fallback or required-value decision explicit.

| [Previous: Write Short Behaviors with Lambdas](127-write-short-behaviors-with-lambdas.md) | [All chapters](../README.md) | [Next: Sort Objects with Advanced Comparators](129-sort-objects-with-advanced-comparators.md) |
| --- | :---: | ---: |

## Create Optional values

Use `Optional.of(value)` for a value that must not be null, `Optional.ofNullable(value)` for a possibly null value, and `Optional.empty()` for no value. Optional is mainly useful as a return type when absence is a normal outcome.

## Transform or provide a fallback

Use `map` to transform a present value and `filter` to keep it only when a condition passes. `orElse` supplies a fallback value; `orElseGet` calls a supplier only when needed. `orElseThrow` reports that a required value is missing.

Avoid calling `get()` without first proving a value is present.

## Use Optional at the boundary

Optional makes absence visible to the caller. It is generally not intended as a field type, method parameter, or replacement for every nullable local variable. Keep the API simple and choose Optional when it clarifies expected absence.

## Solved review questions

1. **What does Optional.empty represent?**

   An absent value.

2. **When is orElseGet different from orElse?**

   orElseGet computes the fallback lazily through a supplier; orElse evaluates its argument before the call.

3. **Should Optional.get be called without checking presence?**

   No. It throws NoSuchElementException when empty.

## Solved exercises

1. **Wrap a possibly null String.**

   Use `Optional.ofNullable(value)`.

2. **Convert a present String to its length.**

   Call `optional.map(String::length)`.

3. **Throw an exception if a required value is absent.**

   Use `orElseThrow(...)`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

class OptionalLookup {
    static Optional<String> findMember(Map<Integer, String> members, int id) {
        return Optional.ofNullable(members.get(id));
    }

    public static void main(String[] args) {
        Map<Integer, String> members = new HashMap<>();
        members.put(12, "Nila");

        String known = findMember(members, 12).orElse("Guest");
        String missing = findMember(members, 99).orElseGet(() -> "Guest-" + 99);
        System.out.println(known);
        System.out.println(missing);
    }
}
```

| [Previous: Write Short Behaviors with Lambdas](127-write-short-behaviors-with-lambdas.md) | [All chapters](../README.md) | [Next: Sort Objects with Advanced Comparators](129-sort-objects-with-advanced-comparators.md) |
| --- | :---: | ---: |
## References

- [Optional API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Optional.html)
