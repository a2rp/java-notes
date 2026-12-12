# 131 - Learn from Complete Java Examples

**Course section:** Section 19 - Practical Java recipes and reference

**Prerequisites:** Chapter 130-solve-common-java-how-to-tasks - Solve Common Java How-to Tasks

**Core idea:** Understand how Java basics combine by reading complete, small examples and tracing their inputs, decisions, and results.

| [Previous: Solve Common Java How-to Tasks](130-solve-common-java-how-to-tasks.md) | [All chapters](../README.md) | [Next: Keep a Java Language Quick Reference](132-keep-a-java-language-quick-reference.md) |
| --- | :---: | ---: |

## Trace a program from main

A Java application commonly begins in `public static void main(String[] args)`. Follow the call order from main into helper methods, note the values passed in, then follow the returned values back to the caller.

Print statements are useful for learning, but real methods should return results when callers need to reuse them.

## Combine objects and collections

A class can model one item, while a List stores many items. Methods can search or summarize the list. Use generics such as `List<Book>` so the compiler checks that the collection contains the intended type.

## Read examples as testable claims

For each example, identify the expected output and try a nearby input. If a method searches a list, test found, missing, and duplicate values. Small examples are easier to change and verify than one large program.

## Solved review questions

1. **Where does a standard Java application begin?**

   In the `main` method.

2. **Why use List<Book> instead of a raw List?**

   Generics let the compiler check the element type and clarify intent.

3. **What cases should a list search example test?**

   A found value, a missing value, and duplicates if they affect the result.

## Solved exercises

1. **What is printed by `Math.max(4, 9)`?**

   9.

2. **What does `List.of("a", "b").size()` return?**

   2.

3. **Why keep a calculation in a method?**

   It can be named, reused, and tested independently from input or output.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Optional;

class Book {
    private final String title;
    private final int pages;

    Book(String title, int pages) {
        this.title = title;
        this.pages = pages;
    }

    String title() { return title; }
    int pages() { return pages; }

    public String toString() {
        return title + " (" + pages + " pages)";
    }
}

class BookShelfExample {
    static Optional<Book> findTitle(List<Book> books, String title) {
        return books.stream()
            .filter(book -> book.title().equalsIgnoreCase(title))
            .findFirst();
    }

    public static void main(String[] args) {
        List<Book> shelf = new ArrayList<>(List.of(
            new Book("Small Java Steps", 180),
            new Book("Clear Code", 240),
            new Book("Daily Practice", 120)
        ));

        shelf.sort(Comparator.comparingInt(Book::pages));
        shelf.forEach(System.out::println);
        System.out.println(findTitle(shelf, "Clear Code").orElseThrow());
    }
}
```

| [Previous: Solve Common Java How-to Tasks](130-solve-common-java-how-to-tasks.md) | [All chapters](../README.md) | [Next: Keep a Java Language Quick Reference](132-keep-a-java-language-quick-reference.md) |
| --- | :---: | ---: |
## References

- [Dev.java tutorials](https://dev.java/learn/)
