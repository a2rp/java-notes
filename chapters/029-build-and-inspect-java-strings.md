# 029 - Build and Inspect Java Strings

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 028 - Understand Operator Precedence  
**Core idea:** Build confidence with text and numeric values through small Java examples.

| [Previous: Understand Operator Precedence](028-understand-operator-precedence.md) | [All chapters](../README.md) | [Next: Join Text with String Concatenation](030-join-text-with-string-concatenation.md) |
| --- | :---: | ---: |

## 1. Create text

A `String` stores text and is written inside double quotes. Strings are objects and are immutable: methods produce results rather than changing the original string.

```java
String language = "Java";
String empty = "";
System.out.println(language);
```

## 2. Find a string's length

The `length()` method returns the number of UTF-16 code units in a string.

```java
String course = "Java basics";
int size = course.length();
System.out.println(size); // 11
```

## 3. Read characters and parts

Indexes begin at zero. `charAt` reads a character at an index; `substring` returns part of the text. The ending substring index is excluded.

```java
String word = "Planet";
char first = word.charAt(0);       // P
String middle = word.substring(1, 4); // lan
```

An index must be within range or Java throws `StringIndexOutOfBoundsException`.

## 4. Search and compare

Useful methods include `contains`, `indexOf`, `startsWith`, `endsWith`, `equals`, `equalsIgnoreCase`, `toUpperCase`, and `toLowerCase`.

```java
String email = "learner@example.com";
boolean hasAt = email.contains("@");
int atIndex = email.indexOf("@");
boolean same = "JAVA".equalsIgnoreCase("java");
```

### Solved review questions

1. Are Java strings mutable? **Answer:** No. They are immutable.
2. What index is the first character? **Answer:** 0.
3. Is the ending index of `substring(start, end)` included? **Answer:** No.

### Solved exercises

1. Find the length of `"Hello"`. **Solution:** `"Hello".length()` returns 5.
2. Get the first character of a non-empty name. **Solution:** `name.charAt(0)`.
3. Check whether text contains `"Java"`. **Solution:** `text.contains("Java")`.

### Solved coding challenge

Inspect a username and print its length, first character, and whether it begins with a chosen prefix.

```java
class UsernameInspector {
    public static void main(String[] args) {
        String username = "javaLearner";
        String prefix = "java";

        System.out.println("Length: " + username.length());
        System.out.println("First character: " + username.charAt(0));
        System.out.println("Has prefix: " + username.startsWith(prefix));
    }
}
```

| [Previous: Understand Operator Precedence](028-understand-operator-precedence.md) | [All chapters](../README.md) | [Next: Join Text with String Concatenation](030-join-text-with-string-concatenation.md) |
| --- | :---: | ---: |
## References

- [Strings in Java](https://dev.java/learn/language/constructs/basics/strings/)
