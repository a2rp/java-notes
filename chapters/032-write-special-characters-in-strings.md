# 032 - Write Special Characters in Strings

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 031 - Combine Strings and Numbers Safely  
**Core idea:** Build confidence with text and numeric values through small Java examples.

| [Previous: Combine Strings and Numbers Safely](031-combine-strings-and-numbers-safely.md) | [All chapters](../README.md) | [Next: Build Text with StringBuilder](033-build-text-with-stringbuilder.md) |
| --- | :---: | ---: |

## 1. Escape characters

A backslash begins an escape sequence inside a Java string or character literal. Common escapes include newline `\n`, tab `\t`, quotation mark `\"`, and backslash `\\`.

```java
System.out.println("First line\nSecond line");
System.out.println("Name:\tKai");
```

## 2. Include quotes and backslashes

Escape a double quote inside a string with `\"`. Escape a backslash with `\\`.

```java
String quote = "She said, \"Ready?\"";
String path = "C:\\notes\\java";
System.out.println(quote);
System.out.println(path);
```

A single quote usually does not need escaping inside a double-quoted string. In a char literal, an apostrophe can be written as `'\''`.

## 3. Unicode escapes

Unicode escapes can represent a code unit, for example `\u0041` for the letter A. Java processes Unicode escapes early, so use them thoughtfully; direct source characters are often easier to read.

### Solved review questions

1. Which escape starts a new line? **Answer:** `\n`.
2. How do you include a double quote inside a string? **Answer:** Use `\"`.
3. How do you write a backslash inside a string? **Answer:** Use `\\`.

### Solved exercises

1. Make a string with two lines. **Solution:** `"Top\nBottom"`.
2. Print `"Java"` including the quotes. **Solution:** `"\"Java\""`.
3. Store a Windows-style path. **Solution:** `"C:\\Users\\Ari"`.

### Solved coding challenge

Print a small two-line card containing a quoted slogan and a tab-separated label.

```java
class TextCard {
    public static void main(String[] args) {
        String slogan = "\"Learn by building.\"";
        String card = "COURSE:\tJava\nSLOGAN:\t" + slogan;
        System.out.println(card);
    }
}
```

| [Previous: Combine Strings and Numbers Safely](031-combine-strings-and-numbers-safely.md) | [All chapters](../README.md) | [Next: Build Text with StringBuilder](033-build-text-with-stringbuilder.md) |
| --- | :---: | ---: |
## References

- [Java string and character literals](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)
