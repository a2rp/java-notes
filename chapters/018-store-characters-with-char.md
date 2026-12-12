# 018 - Store Characters with char

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 017 - Represent True and False with Booleans  
**Core idea:** Store Characters with char builds on the previous lesson with practical Java examples.

| [Previous: Represent True and False with Booleans](017-represent-true-and-false-with-booleans.md) | [All chapters](../README.md) | [Next: Choose Types for Real Values](019-choose-types-for-real-values.md) |
| --- | :---: | ---: |

## 1. A character value

Java's primitive `char` stores a 16-bit UTF-16 code unit. A simple character literal uses single quotes.

```java
char initial = 'M';
char grade = 'A';
char digit = '7';
```

A `char` is not the same as a one-character `String`. Character literals use single quotes; strings use double quotes.

```java
char symbol = '#';
String word = "Java";
```

## 2. Characters have numeric code units

A `char` has a numeric value in the UTF-16 encoding. This makes it possible to convert between a character and its code unit.

```java
char letter = 'A';
int codeUnit = letter;
System.out.println(codeUnit); // 65
```

This is useful for basic character arithmetic, but it is not a complete model for every human-written symbol.

## 3. Unicode limits to understand

Many common characters fit in one `char`. Some Unicode symbols are represented by a surrogate pair, which uses two `char` values. Therefore, a `char` does not always equal one visible Unicode character. Use a `String` when storing arbitrary text.

```java
String greeting = "Hello, world!";
System.out.println(greeting.length());
```

## 4. Update a character

A variable of type `char` can be reassigned another character value.

```java
char response = 'N';
response = 'Y';
System.out.println(response);
```

### Solved review questions

1. Which quote style is used for a character literal? **Answer:** Single quotes.
2. Is `'A'` the same type as `"A"`? **Answer:** No. The first is `char`; the second is `String`.
3. Does one `char` always represent one visible symbol? **Answer:** No. Some Unicode symbols need a surrogate pair.

### Solved exercises

1. Store the letter Z. **Solution:** `char initial = 'Z';`
2. Store the number character 4. **Solution:** `char digit = '4';`
3. Convert the character `'B'` to its numeric code unit. **Solution:** `int code = 'B';`

### Solved coding challenge

Print a student's initial and grade, then display the initial's numeric code unit.

```java
class StudentMark {
    public static void main(String[] args) {
        char initial = 'L';
        char grade = 'B';
        int codeUnit = initial;

        System.out.println("Initial: " + initial);
        System.out.println("Grade: " + grade);
        System.out.println("Initial code unit: " + codeUnit);
    }
}
```

| [Previous: Represent True and False with Booleans](017-represent-true-and-false-with-booleans.md) | [All chapters](../README.md) | [Next: Choose Types for Real Values](019-choose-types-for-real-values.md) |
| --- | :---: | ---: |
## References

- [Primitive types: char](https://dev.java/learn/language/constructs/basics/primitive-types/)
