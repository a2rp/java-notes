# 125 - Match Text with Java Regular Expressions

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 124-describe-code-with-java-annotations - Describe Code with Java Annotations

**Core idea:** Use regular expressions to describe text patterns, then use Pattern and Matcher to validate or extract matches.

| [Previous: Describe Code with Java Annotations](124-describe-code-with-java-annotations.md) | [All chapters](../README.md) | [Next: Run Work with Java Threads](126-run-work-with-java-threads.md) |
| --- | :---: | ---: |

## Write a pattern

A regular expression describes a pattern such as digits, word characters, or a fixed format. In Java source, backslashes must be escaped inside String literals, so the regex `\d+` is written as `"\\d+"`.

Use `String.matches(regex)` when the entire string must match. For searching within a larger string, compile a Pattern and use Matcher.find().

## Capture groups and matches

Parentheses create capture groups. With a Matcher, call `find()` to locate the next match, then `group()` for the whole match or `group(1)` for the first captured group. Call `matches()` when the entire input must fit the pattern.

## Keep validation readable

Regular expressions are useful for simple formats, but a match does not prove that a value is meaningful or accepted by a real service. Keep patterns understandable, test valid and invalid boundaries, and use dedicated parsers for complex formats such as dates.

## Solved review questions

1. **What does Matcher.find do?**

   It searches for the next matching region inside the input.

2. **What does String.matches require?**

   The entire string to match the regular expression.

3. **Why is `\d+` written with extra slashes in a Java String?**

   The Java string literal must escape each backslash before the regex engine receives it.

## Solved exercises

1. **Match exactly three digits.**

   Use `"\\d{3}"` with `matches()`.

2. **Extract a sequence of digits from text.**

   Compile a Pattern and use a Matcher with `find()`, then read `group()`.

3. **Why test pattern boundaries?**

   To ensure near-misses such as too few or too many characters are rejected.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

class ExtractOrderIds {
    public static void main(String[] args) {
        Pattern orderPattern = Pattern.compile("ORD-(\\d{4})");
        Matcher matcher = orderPattern.matcher("New ORD-2048, then ORD-9912");

        while (matcher.find()) {
            System.out.println("Full code: " + matcher.group());
            System.out.println("Number: " + matcher.group(1));
        }

        String candidate = "ORD-1024";
        System.out.println("Valid format: " + orderPattern.matcher(candidate).matches());
    }
}
```

| [Previous: Describe Code with Java Annotations](124-describe-code-with-java-annotations.md) | [All chapters](../README.md) | [Next: Run Work with Java Threads](126-run-work-with-java-threads.md) |
| --- | :---: | ---: |
## References

- [Pattern API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html)
