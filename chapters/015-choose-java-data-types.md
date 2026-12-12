# 015 - Choose the Right Java Data Type

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 014 - Use Variables in Practical Calculations  
**Core idea:** A type tells Java what kind of value a variable stores and which operations make sense for that value.

| [Previous: Use Variables in Practical Calculations](014-use-variables-in-practical-calculations.md) | [All chapters](../README.md) | [Next: Store Whole and Decimal Numbers](016-store-whole-and-decimal-numbers.md) |
| --- | :---: | ---: |

## 1. Primitive and reference types

Java has eight primitive types: `byte`, `short`, `int`, `long`, `float`, `double`, `boolean`, and `char`. Reference types describe objects, including `String`, arrays, and classes.

```java
int visitorCount = 42;
double temperature = 21.5;
boolean isOpen = true;
char section = 'B';
String courseName = "Java Basics";
```

Choose a type that fits the meaning and range of a value. A count is usually an integer, a measurement may need a decimal, and a yes-or-no fact uses `boolean`.

## 2. Common primitive choices

`int` is the common whole-number type. Use `long` for larger whole-number values and add `L` to a long literal. Use `double` for everyday approximate decimal calculations. `float` uses less precision and needs an `f` suffix.

```java
int books = 12;
long population = 8_100_000_000L;
float screenScale = 1.25f;
double distanceKm = 14.75;
```

Floating-point values are approximate. For exact financial amounts, use `BigDecimal` rather than assuming `double` stores every decimal exactly.

## 3. Values and variables

A variable declaration combines a type with a name. Its assigned value must be compatible with that type.

```java
int seats = 30;
seats = 28;
// seats = "many"; // Does not compile: String is not an int
```

A `char` uses single quotes and stores one UTF-16 code unit. A `String` uses double quotes and can contain text.

```java
char grade = 'A';
String message = "Excellent work";
```

## 4. Default values and local variables

Fields receive default values such as `0`, `false`, or `null`. Local variables inside a method do not receive an automatic usable value; assign them before reading them.

```java
class Defaults {
    int fieldCount; // defaults to 0

    void printCount() {
        int localCount = 3;
        System.out.println(fieldCount + localCount);
    }
}
```

### Solved review questions

1. Which primitive type represents true or false? **Answer:** `boolean`.
2. Which type is commonly used for a whole-number count? **Answer:** `int`.
3. Does `char` use double quotes? **Answer:** No. A character literal uses single quotes, such as `'A'`.

### Solved exercises

1. Declare a whole-number variable for 18 lessons: **Solution:** `int lessonCount = 18;`
2. Declare a decimal variable for a 4.5-hour duration: **Solution:** `double durationHours = 4.5;`
3. Store whether a task is complete: **Solution:** `boolean isComplete = true;`

### Solved coding challenge

Declare values for a book title, page count, reading progress, and completion state, then print them.

```java
class ReadingRecord {
    public static void main(String[] args) {
        String title = "River of Stars";
        int pages = 240;
        double progressPercent = 37.5;
        boolean finished = false;

        System.out.println(title);
        System.out.println("Pages: " + pages);
        System.out.println("Progress: " + progressPercent + "%");
        System.out.println("Finished: " + finished);
    }
}
```

| [Previous: Use Variables in Practical Calculations](014-use-variables-in-practical-calculations.md) | [All chapters](../README.md) | [Next: Store Whole and Decimal Numbers](016-store-whole-and-decimal-numbers.md) |
| --- | :---: | ---: |
## References

- [Java Language Basics](https://dev.java/learn/language-basics/)
