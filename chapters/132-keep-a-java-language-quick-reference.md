# 132 - Keep a Java Language Quick Reference

**Course section:** Section 19 - Practical Java recipes and reference

**Prerequisites:** Chapter 131-learn-from-complete-java-examples - Learn from Complete Java Examples

**Core idea:** Use a compact reference to recall common Java syntax and APIs, while checking details in the code and documentation for the JDK in use.

| [Previous: Learn from Complete Java Examples](131-learn-from-complete-java-examples.md) | [All chapters](../README.md) |
| --- | :---: |

## Core syntax at a glance

A variable declares a type and name, such as `int count = 3;`. An `if` selects a branch, `for` repeats with a counter, and enhanced for iterates values: `for (String name : names)`. A method declares a return type, name, parameters, and body.

Use `final` for a variable that should not be reassigned. Use `return` to send a result back from a method.

## Common library choices

Use String for text, StringBuilder for repeated text construction, List for ordered elements, Set for unique elements, and Map for key-value associations. Choose ArrayList, HashSet, TreeSet, HashMap, TreeMap, or linked variants based on required access and iteration order.

Use Optional for an optionally present return value, Pattern and Matcher for regular expressions, and Comparator for custom sorting.

## Exceptions, files, and concurrency reminders

Catch specific exceptions that you can handle. Use try-with-resources for closeable objects. Use Path and Files for file paths and common file work. Start a thread with `start()`, not by directly calling `run()`, and coordinate shared mutable state.

This chapter is a memory aid, not a substitute for understanding each API's contract or the JDK version available to a project.

## Solved review questions

1. **Which interface represents unique elements?**

   Set.

2. **Which utility builds text repeatedly?**

   StringBuilder.

3. **What closes a resource automatically at the end of a block?**

   Try-with-resources.

## Solved exercises

1. **Choose a type for key-to-value lookup.**

   Map.

2. **Choose a collection that retains insertion order and allows duplicates.**

   List, such as ArrayList.

3. **Choose the method that starts a new Thread.**

   `start()`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;

class JavaQuickReference {
    static Optional<String> findLongest(List<String> values) {
        return values.stream().max(Comparator.comparingInt(String::length));
    }

    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Ari", "Mira", "Sanjay"));
        names.sort(Comparator.naturalOrder());

        Map<String, Integer> lengths = names.stream()
            .collect(java.util.stream.Collectors.toMap(name -> name, String::length));
        String longest = findLongest(names).orElse("none");

        System.out.println(lengths);
        System.out.println("Longest: " + longest);
    }
}
```

| [Previous: Learn from Complete Java Examples](131-learn-from-complete-java-examples.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Java Language Specification](https://docs.oracle.com/javase/specs/jls/se25/html/)
