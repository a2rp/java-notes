# 130 - Solve Common Java How-to Tasks

**Course section:** Section 19 - Practical Java recipes and reference

**Prerequisites:** Chapter 129-sort-objects-with-advanced-comparators - Sort Objects with Advanced Comparators

**Core idea:** Combine familiar Java methods into small reusable recipes for common everyday programming tasks.

| [Previous: Sort Objects with Advanced Comparators](129-sort-objects-with-advanced-comparators.md) | [All chapters](../README.md) | [Next: Learn from Complete Java Examples](131-learn-from-complete-java-examples.md) |
| --- | :---: | ---: |

## Transform and inspect text

Use `trim()` to remove surrounding whitespace, `toUpperCase(Locale.ROOT)` for locale-independent uppercase transformations, and `contains` or `startsWith` for simple checks. Use `StringBuilder` when repeatedly building text inside a loop.

To count words in simple whitespace-separated text, handle blank input first, then split on `\\s+`. Real natural-language word counting needs more rules for punctuation and languages.

## Work with numbers and collections

Use `Math.max` and `Math.min` for bounds, `Collections.frequency` for occurrence counts, and `List.sort` with a Comparator for ordered output. Check for empty data before calculating an average or reading the first item.

## Break recipes into methods

Give each helper a clear input and result. A method that finds the highest score should return it; a separate method can format or print the result. Validate inputs where the contract requires non-empty or positive values.

Prefer standard library methods for well-known operations rather than reimplementing them without a reason.

## Solved review questions

1. **Why should a word-count helper handle blank input separately?**

   Splitting a blank string can produce an empty token rather than a meaningful zero-word result.

2. **Which class helps build text repeatedly inside a loop?**

   StringBuilder.

3. **What should an average method do with an empty list?**

   Define a clear behavior, such as rejecting the input or returning an OptionalDouble.

## Solved exercises

1. **Find the larger of two integers.**

   Use `Math.max(first, second)`.

2. **Count occurrences of a value in a List.**

   Use `Collections.frequency(list, value)`.

3. **Build uppercase text consistently regardless of the default locale.**

   Use `text.toUpperCase(Locale.ROOT)`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.List;

class ScoreSummary {
    static int highest(List<Integer> scores) {
        if (scores.isEmpty()) {
            throw new IllegalArgumentException("scores must not be empty");
        }
        int best = scores.get(0);
        for (int score : scores) {
            best = Math.max(best, score);
        }
        return best;
    }

    static double average(List<Integer> scores) {
        if (scores.isEmpty()) {
            throw new IllegalArgumentException("scores must not be empty");
        }
        long total = 0;
        for (int score : scores) {
            total += score;
        }
        return (double) total / scores.size();
    }

    public static void main(String[] args) {
        List<Integer> scores = List.of(78, 92, 85, 92);
        System.out.println("Highest: " + highest(scores));
        System.out.println("Average: " + average(scores));
    }
}
```

| [Previous: Sort Objects with Advanced Comparators](129-sort-objects-with-advanced-comparators.md) | [All chapters](../README.md) | [Next: Learn from Complete Java Examples](131-learn-from-complete-java-examples.md) |
| --- | :---: | ---: |
## References

- [Dev.java learning tutorials](https://dev.java/learn/)
