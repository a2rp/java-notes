# 137 - Process Collections with Java Streams

**Course section:** Section 21 - Java streams, testing, builds, and modern syntax

**Prerequisites:** Chapter 136-understand-big-o-and-basic-search - Understand Big O and Basic Search

**Core idea:** Build a stream pipeline from a source, lazy intermediate operations, and one terminal operation to transform or summarize data.

| [Previous: Understand Big O and Basic Search](136-understand-big-o-and-basic-search.md) | [All chapters](../README.md) | [Next: Test Java Code with JUnit](138-test-java-code-with-junit.md) |
| --- | :---: | ---: |

## A stream is a processing pipeline

A Stream does not store its own collection of values. It carries elements from a source, such as a List, through operations that select, transform, or summarize them. The source is not changed by ordinary stream operations.

A pipeline usually has a source, zero or more intermediate operations, and one terminal operation.

## Filter and map

`filter` keeps values that satisfy a Predicate. `map` transforms each remaining value. Intermediate operations are lazy, so work begins when a terminal operation such as `toList`, `count`, `sum`, or `forEach` runs.

```java
List<String> result = names.stream()
    .filter(name -> !name.isBlank())
    .map(String::toUpperCase)
    .toList();
```

## Sort, reduce, and consume once

Operations such as `sorted` and `distinct` can require state. `reduce` combines values into one result, while specialized streams such as IntStream offer `sum` and `average`. A stream is consumed by its terminal operation and cannot be reused; obtain a new stream from the source for another traversal.

Avoid side effects inside pipelines where possible, and use sequential streams by default. Parallel processing needs independent operations and measurement.

## Solved review questions

1. **Does a stream hold its own stored collection?**

   No. It processes elements from a source.

2. **When does a lazy filter actually run?**

   When a terminal operation traverses the pipeline.

3. **Can a consumed stream be used a second time?**

   No. Create another stream from its source.

## Solved exercises

1. **Keep only scores at least 70 and return them as a list.**

   Use `scores.stream().filter(score -> score >= 70).toList()`.

2. **Convert names to lowercase.**

   Use `names.stream().map(String::toLowerCase)` followed by a terminal operation.

3. **What does IntStream.sum return?**

   The sum of the primitive int elements.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.List;

class StreamScores {
    public static void main(String[] args) {
        List<Integer> scores = List.of(62, 88, 74, 91, 55);
        List<Integer> passing = scores.stream()
            .filter(score -> score >= 70)
            .sorted()
            .toList();

        int totalPassing = passing.stream()
            .mapToInt(Integer::intValue)
            .sum();

        System.out.println("Passing scores: " + passing);
        System.out.println("Passing total: " + totalPassing);
    }
}
```

| [Previous: Understand Big O and Basic Search](136-understand-big-o-and-basic-search.md) | [All chapters](../README.md) | [Next: Test Java Code with JUnit](138-test-java-code-with-junit.md) |
| --- | :---: | ---: |
## References

- [Stream API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)
